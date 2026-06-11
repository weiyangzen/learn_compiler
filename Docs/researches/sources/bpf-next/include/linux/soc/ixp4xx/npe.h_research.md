# Research: sources/bpf-next/include/linux/soc/ixp4xx/npe.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/ixp4xx/npe.h`
- Purpose: public API for IXP4xx Network Processing Engine control and messaging.
- Important symbols: MMIO register layout `struct npe_regs`, runtime handle `struct npe`, helper `npe_name()`, and operations for run-state, message send/recv, firmware loading, request/release.
- Dependencies/integration: uses `regmap`, MMIO, `struct device`, and an external `npe_names[]` table.
- Risks/study notes: register layout and firmware messaging are hardware ABI surfaces; no config guards or stubs here, so inclusion assumes the subsystem is built.
