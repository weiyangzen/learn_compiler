# Research: sources/bpf-next/drivers/input/input-compat.h

Source group: `group-002015-be22be66f9c3`
Grouped report: `Docs/researches/groups/group-002015-be22be66f9c3_research.md`

## `sources/bpf-next/drivers/input/input-compat.h`
- Purpose: declarations and compat structure definitions for 32-bit input ABI handling.
- Important symbols: `struct input_event_compat`, `struct ff_periodic_effect_compat`, `struct ff_effect_compat`, inline `input_event_size()`, function prototypes.
- Dependencies: `linux/compat.h`, `linux/input.h`, compile-time `CONFIG_COMPAT`.
- Integration role: shared header for evdev/input core code that needs to size or translate user-visible structs.
- Risks/study notes: `input_event_size()` changes with compat syscall state and time ABI, so read/write paths must use it consistently rather than `sizeof(struct input_event)`.
