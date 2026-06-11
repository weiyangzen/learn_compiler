# Research: sources/bpf-next/arch/s390/include/asm/cmb.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/cmb.h`
Purpose/role: small API surface for channel-measurement block control and reads. It exposes enable/disable operations plus per-index or bulk read helpers.

Dependencies/integration: ties CCW devices to the `uapi/asm/cmb.h` data format. Study note: this is purely a declaration header; measurement semantics live elsewhere.
