# Research: sources/bpf-next/drivers/input/input-core-private.h

Source group: `group-002015-be22be66f9c3`
Grouped report: `Docs/researches/groups/group-002015-be22be66f9c3_research.md`

## `sources/bpf-next/drivers/input/input-core-private.h`
- Purpose: small private header for input-core-internal entry points.
- Important symbols: forward decl of `struct input_dev`; declarations for `input_mt_release_slots()` and `input_handle_event()`.
- Dependencies: none beyond input core implementation files.
- Integration role: lets helpers like multitouch code call core internals without exporting them to drivers.
- Risks/study notes: explicit comment says these APIs are not for drivers/handlers; useful boundary marker for what is considered internal coupling.
