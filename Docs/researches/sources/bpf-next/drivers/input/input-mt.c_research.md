# Research: sources/bpf-next/drivers/input/input-mt.c

Source group: `group-002015-be22be66f9c3`
Grouped report: `Docs/researches/groups/group-002015-be22be66f9c3_research.md`

## `sources/bpf-next/drivers/input/input-mt.c`
- Purpose: multitouch helper library for slot management, pointer emulation, frame sync, and slot assignment.
- Important symbols: `input_mt_init_slots()`, `input_mt_report_slot_state()`, `input_mt_report_pointer_emulation()`, `input_mt_drop_unused()`, `input_mt_sync_frame()`, `input_mt_assign_slots()`, `input_mt_get_slot_by_key()`.
- Dependencies: `linux/input/mt.h`, input core private helpers, per-device `event_lock`, optional reduced-matrix storage `mt->red`.
- Integration role: shared library used by MT-capable drivers and by input core reset/inhibit paths; manages `dev->mt` state and associated ABS capability setup.
- Risks/study notes: several routines require `event_lock` held or acquire it internally; slot assignment uses reduced-matrix heuristics rather than a named external algorithm; pointer emulation behavior changes with `INPUT_MT_*` flags.
