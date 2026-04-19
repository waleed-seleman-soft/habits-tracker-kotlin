# Habit Tracker App

HabitFlow is a modern Android habit tracker built with Kotlin and Jetpack Compose. It helps users create habits, track daily progress, monitor streaks, review analytics, and receive reminders for unfinished habits.

## Screenshots

<p align="center">
  <img src="screenshots/home.jpg" alt="Home screen" width="18%" />
  <img src="screenshots/today%20habit.jpg" alt="Today habits screen" width="18%" />
  <img src="screenshots/add%20habit.jpg" alt="Add habit screen" width="18%" />
  <img src="screenshots/manage%20habit.jpg" alt="Manage habits screen" width="18%" />
  <img src="screenshots/settings.jpg" alt="Settings screen" width="18%" />
</p>

<p align="center">
  <img src="screenshots/analytics.jpg" alt="Analytics screen" width="18%" />
</p>

## Features

- Create, edit, and delete habits
- Categories: Health, Study, Fitness, Reading, Work, Other
- Scheduling: Daily, Weekly, and Custom days
- Track completion, skip a day, or update partial progress
- Current streak and best streak per habit
- Dashboard with today's habits, progress, and motivational quote
- Weekly chart and monthly completion analytics
- 30-day challenge controls with persistent target/day settings
- Per-habit exact reminder time with `AlarmManager`
- Smart evening reminder for unfinished habits with `WorkManager`
- Local persistence with Room database

## Tech Stack

- Kotlin
- Jetpack Compose
- Material 3
- MVVM
- Clean Architecture
- Hilt
- Room
- Coroutines + Flow
- Navigation Compose
- WorkManager
- AlarmManager
- SharedPreferences

## Project Structure

```text
app/src/main/java/com/waleed/habit_tracker_kotlin/
|- data/
|  |- local/
|  |- preferences/
|  |- repository/
|- di/
|- domain/
|  |- model/
|  |- repository/
|  |- usecase/
|- ui/
|- worker/
|- core/
```

## Persistence

- Habits, schedules, and daily records are stored in Room
- Reminder toggles are stored in `SharedPreferences`
- Challenge days and challenge target are stored in `SharedPreferences`

## Reminder Behavior

- Habit reminder: exact alarm at the user-selected time for that habit
- Smart reminder: evening check that sends a notification only when there are unfinished habits for today
- Tapping a notification opens the app

## Notes

- Notification permission is required on Android 13 and above.

