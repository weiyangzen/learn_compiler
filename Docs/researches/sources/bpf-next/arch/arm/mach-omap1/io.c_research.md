# Research: sources/bpf-next/arch/arm/mach-omap1/io.c

Source group: `group-000701-19a8d9004ff7`
Grouped report: `Docs/researches/groups/group-000701-19a8d9004ff7_research.md`

## `sources/bpf-next/arch/arm/mach-omap1/io.c`
Purpose: installs early static MMIO mappings for OMAP1 and provides exported raw physical-address access helpers. Important symbols: `omap1_io_desc[]`, `omap1_map_io()`, `omap1_init_early()`, `omap_read{b,w,l}()`, `omap_write{b,w,l}()`. Dependencies/integration: called during machine setup before most drivers; `omap1_init_early()` also runs revision detection and TIPB erratum workaround. Risks/study notes: exported direct-access helpers bypass normal `ioremap()` discipline and are explicitly discouraged in the comment, but they underpin much of the older mach code.
