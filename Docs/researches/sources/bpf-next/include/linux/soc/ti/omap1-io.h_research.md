# Research: sources/bpf-next/include/linux/soc/ti/omap1-io.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/ti/omap1-io.h`
- Purpose: legacy OMAP1 raw-IO helpers and large fixed physical register map for clocks, muxing, ULPD, and related blocks.
- Important symbols: optional `omap_read*/write*` accessors, numerous absolute register addresses, and bit definitions for ULPD/clock control.
- Dependencies/integration: active on `CONFIG_ARCH_OMAP1`, with compile-test stubs otherwise. Comments explicitly prefer `ioremap + __raw_read/write` where possible.
- Risks/study notes: this is old-style absolute-address programming; wrong SoC assumptions or use outside OMAP1 would be catastrophic. Several macros are 16-bit-register oriented even though type signatures are generic.
