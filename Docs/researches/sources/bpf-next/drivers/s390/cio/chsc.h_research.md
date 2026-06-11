# Research: sources/bpf-next/drivers/s390/cio/chsc.h

Source group: `group-003156-875e7690b54f`
Grouped report: `Docs/researches/groups/group-003156-875e7690b54f_research.md`

## `sources/bpf-next/drivers/s390/cio/chsc.h`
Purpose: CHSC-visible request/response layout definitions, exported helpers, and CSS characteristic bitfields.

- Important symbols: `struct css_chsc_char` exposes feature bits like `secm`, `scmc`, `scssc`, `pnso`; descriptor structs `channel_path_desc_fmt1/fmt3`; measurement structs `cmg_cmcb`, `cmg_entry`, `cmg_ext_entry`; request blocks for SSQD, SCSSC, SCPD, SDA, SCM info.
- API surface: declarations for SSD/descriptor queries, facility enablement, channel-path online/offline/vary, measurement chars, logging (`chsc_siosl`), SCM info, PNSO, CSSID/IID lookup.
- Dependencies: architecture CHSC/QDIO headers and `chpid.h`; optional SCM support is stubbed out with inline no-op helpers when `CONFIG_SCM_BUS` is disabled.
- Integration role: ABI-ish local contract between callers and CHSC wrapper implementation; structure packing/alignment is hardware-facing.
- Risks: bitfield layout and `__packed __aligned(PAGE_SIZE)` are critical; misuse would corrupt hardware command blocks.
- Study notes: `NR_MEASUREMENT_CHARS` and related structs are shared by both CHP sysfs binary attributes and `chsc_get_channel_measurement_chars()`.
