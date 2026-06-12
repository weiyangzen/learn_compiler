# Research: sources/distcc/src/mon-gnome.c

## Purpose
- Implements a GTK-based live monitor for distcc task activity and local load averages.

## Important APIs/Data Structures
- Uses GTK list/tree models plus `struct dcc_history` and `struct dcc_task_state`.
- Major functions include `dcc_setup_tree_model`, `dcc_update_store_from_tasks`, `dcc_gnome_update_cb`, `dcc_gnome_make_proc_view`, `dcc_gnome_make_load_bar`, and `main`.
- Maintains color/state mappings for `enum dcc_phase`.

## Control Flow
- `main` lowers process priority, initializes GTK, creates state colors, builds the UI, and enters the GTK main loop.
- Periodic callbacks poll task state via `dcc_mon_poll` and update the tree model, inserting or refreshing rows and pushing phase history.
- Separate periodic load updates sample `getloadavg` and refresh a status bar.

## Dependencies
- Depends on `mon.h`, `history.c`, GTK, and unlisted renderer/UI helpers.
- Uses monitoring data produced by `mon.c` and generic trace/log support.

## Integration Points
- Provides a graphical consumer of the file-based monitoring interface exported by `mon.c`/`mon.h`.
- History tracking integrates directly with `history.c` to render per-slot phase evolution.

## Risks
- UI model synchronization with a changing task list is nontrivial and can drift if sort/order assumptions break.
- GTK API version differences and optional icon handling increase portability burden.
- Monitor polling adds periodic work and must avoid interfering with compilation responsiveness.

## Test/Build Signals
- GUI-heavy standalone tool; build coverage requires GTK development headers and libraries.
- Callback-driven behavior suggests manual or integration testing is more realistic than isolated unit tests.
