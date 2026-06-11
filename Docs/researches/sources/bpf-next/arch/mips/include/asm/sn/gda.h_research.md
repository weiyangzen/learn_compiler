# Research: sources/bpf-next/arch/mips/include/asm/sn/gda.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/sn/gda.h`
- Purpose: defines the Global Data Area shared between PROM, SYMMON, and kernel on SGI SN systems.
- Important symbols: `gda_t`, layout offsets for assembly, `GDA_VERSION`, `GDA` accessor, and PROM operation request codes like `PROMOP_HALT`, `PROMOP_REBOOT`, `PROMOP_IMODE`.
- Integration: firmware/kernel handoff structure carrying master CPU, hooked exception handlers, partition info, symbol tables, and NASID table.
- Risks/study notes: layout is firmware ABI; fields are versioned and comments indicate compatibility assumptions. `PROMOP_REG` ties PROM requests to a specific PI register location, so misuse has hardware effects.
