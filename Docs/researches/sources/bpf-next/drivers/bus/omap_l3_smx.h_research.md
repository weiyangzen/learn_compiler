# Research: sources/bpf-next/drivers/bus/omap_l3_smx.h

Source group: `group-001079-cd48924e997c`
Grouped report: `Docs/researches/groups/group-001079-cd48924e997c_research.md`

## `sources/bpf-next/drivers/bus/omap_l3_smx.h`
- Purpose: private header for OMAP3 L3 SMX register layout, error/status bit definitions, initiator/error enums, agent-base lookup tables, and the controller instance structure.
- Important symbols: `struct omap3_l3`, `enum omap3_l3_initiator_id`, `enum omap3_l3_code`, `omap3_l3_app_bases[]`, `omap3_l3_debug_bases[]`, and the low-level `__raw_readll/__raw_writell` macros.
- Dependencies/integration: `omap_l3_smx.c` depends on these tables to map status bits to block base offsets and to render errors meaningfully.
- Risks/study notes: large static arrays in a header assume single-user inclusion; debug-base coverage is sparse compared with app-base coverage; the header carries its own raw 64-bit IO helpers, which is fragile and architecture-sensitive.
