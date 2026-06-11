# Research: sources/bpf-next/drivers/mfd/wm831x-otp.c

Source group: `group-002298-5c39d5f5ee8e`
Grouped report: `Docs/researches/groups/group-002298-5c39d5f5ee8e_research.md`

## `sources/bpf-next/drivers/mfd/wm831x-otp.c`
- Purpose: exposes the WM831x unique ID and feeds it into the kernel randomness pool.
- Important symbols/config: `wm831x_unique_id_read()` reads 16 bytes from `WM831X_UNIQUE_ID_1..8`; `unique_id_show()` formats them as `%*phN`; `wm831x_otp_init()` creates the `unique_id` sysfs attribute and calls `add_device_randomness()`.
- Dependencies/integration: depends on core reg-read helpers and is invoked from `wm831x_device_init()` after child registration.
- Risks: `unique_id_show()` returns `0` on read failure instead of propagating an errno; sysfs file creation failure is logged but not fatal; no locking around the ID read is used here.
- Study notes: this is a narrow utility module, not OTP programming logic despite the filename.
