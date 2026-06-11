# Research: sources/bpf-next/drivers/s390/cio/orb.h

Source group: `group-003157-0c319a85ad7c`
Grouped report: `Docs/researches/groups/group-003157-0c319a85ad7c_research.md`

## `sources/bpf-next/drivers/s390/cio/orb.h`
- Purpose: ABI definitions for command-mode, transport-mode, and EADM ORBs plus the shared `union orb`.
- Important symbols: `struct cmd_orb`, `struct tm_orb`, `struct eadm_orb`, `union orb`.
- Dependencies: only fixed-width types and DMA address types.
- Integration role: shared wire-format contract used by CCW I/O, transport-mode I/O, and EADM start paths.
- Risks: packed bitfields are architecture-facing; layout changes would be ABI breaks. Consumers assume exact alignment (`__aligned(4)`).
- Study notes: compare field usage with `device_fsm.c`, `eadm_sch.c`, and low-level `ssch()` callers.
