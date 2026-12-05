# Shell Sprint Board: design options

A static gallery of redesign options for the Shell team's sprint board, built so the team can compare them and pick one.

- `index.html`: the gallery, with a recommendation and every option.
- `v0/`: the current board, for comparison.
- `v1/` to `v7/`: the design options. `v7` is the recommended one.

Every page has a bar at the top for moving between options. The pages switch between Japanese (the default) and English, and between light and dark themes.

All names, tasks and links on these pages are invented sample data. The clock is fixed to Fri 4 Dec 2026, 11:00 JST, so every option shows the same moment. Useful URL parameters: `?lang=en`, `?theme=dark`, `?view=leads` (or `timeline`, `sprints`, `releases`, `retro`, `people`), and `?noitems` for the empty-sprint state.

Plain static files with no build step, so any static host can serve them.
