# Research: sources/bpf-next/kernel/time/posix-clock.c

Source group: `group-003938-a1211d7015fb`
Grouped report: `Docs/researches/groups/group-003938-a1211d7015fb_research.md`

## `sources/bpf-next/kernel/time/posix-clock.c`
- Purpose: implements dynamic POSIX clock device registration and file-backed `clockid_t` operations.
- Important symbols/config:
  - File operations for `/dev/ptp*`-style dynamic clocks: `posix_clock_read`, `poll`, `ioctl`, `open`, `release`.
  - Registration API: `posix_clock_register()` / `posix_clock_unregister()`.
  - Dynamic clock dispatch helpers: `get_clock_desc()`, `pc_clock_adjtime()`, `pc_clock_gettime()`, `pc_clock_getres()`, `pc_clock_settime()`.
  - Exported `const struct k_clock clock_posix_dynamic` bridges POSIX timer core to fd-derived clocks.
- Dependencies/integration:
  - Uses `clockid_to_fd(id)` encoding, `struct posix_clock` ops table, `cdev_device_add()`, and `posix-timers.h` dynamic clock plumbing.
  - Open files carry a `posix_clock_context` in `private_data`; operations first resolve this to a non-zombie clock under `rwsem`.
- Risks/study notes:
  - The zombie mechanism is central: unregistered clocks remain safely rejectable for stale file descriptors via `get_posix_clock()`.
  - Permission checks for `clock_settime`/`clock_adjtime` are based on the file’s open mode (`FMODE_WRITE`), not capabilities in this layer.
  - `get_clock_desc()` validates the file really came from `posix_clock_open()`, preventing arbitrary-fd misuse.
