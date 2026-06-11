# Research: sources/bpf-next/drivers/platform/raspberrypi/vchiq-interface/vchiq_debugfs.c

Source group: `group-003075-0a0b19d9d664`
Grouped report: `Docs/researches/groups/group-003075-0a0b19d9d664_research.md`

## `sources/bpf-next/drivers/platform/raspberrypi/vchiq-interface/vchiq_debugfs.c`
- Purpose: Debugfs surface for global VCHIQ state and per-instance knobs.
- Key symbols: global dirs `vchiq` and `clients`; files `state`, per-PID `use_count`, `trace`; writable `trace` toggles per-instance tracing.
- Dependencies: `CONFIG_DEBUG_FS`, seq_file helpers, exported VCHIQ introspection functions.
- Integration role: created during VCHIQ probe and when individual userspace instances open the char device.
- Risks/study notes: single global debugfs root means only one active VCHIQ hierarchy is assumed; without `CONFIG_DEBUG_FS` the functions become no-ops.
