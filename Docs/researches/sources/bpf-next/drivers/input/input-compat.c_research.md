# Research: sources/bpf-next/drivers/input/input-compat.c

Source group: `group-002015-be22be66f9c3`
Grouped report: `Docs/researches/groups/group-002015-be22be66f9c3_research.md`

## `sources/bpf-next/drivers/input/input-compat.c`
- Purpose: userspace ABI compatibility wrappers for 32-bit input event and force-feedback structures.
- Important symbols: `input_event_from_user()`, `input_event_to_user()`, `input_ff_effect_from_user()`, `input_bits_to_string()`, plus `CONFIG_COMPAT` split paths.
- Dependencies: `input-compat.h` layout definitions, `in_compat_syscall()`, `COMPAT_USE_64BIT_TIME`, `compat_ptr()`, safe copy helpers.
- Integration role: used by evdev and input core proc/sysfs formatting so one kernel can serve both native and compat callers correctly.
- Risks/study notes: structure layout and pointer-field handling are ABI-critical; the FF compat path relies on `custom_data` being the last field in the compat struct.
