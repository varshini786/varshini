# ATG Django Auth (Patient/Doctor)

A simple Django app with:
- Signup for Patient/Doctor (with profile photo + address)
- Login
- Auto-redirect to Doctor or Patient dashboard
- Dashboards show all details you entered

## 1) Setup (Very Simple)

```bash
python -m venv venv
# Windows:
venv\Scripts\activate
# macOS/Linux:
# source venv/bin/activate

pip install -r requirements.txt
python manage.py makemigrations
python manage.py migrate
python manage.py runserver
```

Open: http://127.0.0.1:8000/

## 2) Pages

- `/signup/` - Create account (choose Patient or Doctor)
- `/login/` - Log in
- After login:
  - Patient -> `/patient-dashboard/`
  - Doctor  -> `/doctor-dashboard/`
- `/logout/` - Log out

## 3) Notes

- Password & Confirm Password are validated by Django automatically.
- Profile picture uploads are stored in `media/profiles/` (created at first upload).
- Admin panel is available at `/admin/` (create an admin: `python manage.py createsuperuser`).

## 4) What to Show in Your Video

1. Sign up as **Patient** (fill **all fields**, upload a small image).
2. Log in and show it redirects to **Patient Dashboard**.
3. Log out.
4. Sign up as **Doctor** and log in — see **Doctor Dashboard**.
5. Show that entering mismatched passwords shows an error on signup.
6. Show address and profile image displayed on the dashboard.

Good luck!
