# Research: sources/bpf-next/arch/mips/include/asm/sn/addrs.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/sn/addrs.h`
- Purpose: high-level SGI SN address-space and node-address conversion layer, with aliases for node-local/remote hub spaces and fixed low-memory structures.
- Important symbols: `NASID_*` helpers, `TO_NODE_*`, `NODE_SWIN_ADDR`, `LOCAL_HUB_*`/`REMOTE_HUB_*`, and KLDIR-derived address macros like `LAUNCH_ADDR`, `NMI_ADDR`, `KLCONFIG_ADDR`, `GDA_ADDR`.
- Integration: foundational address algebra for nearly every SGI SN/IP27 subsystem; other SN headers build on these macros instead of open-coding XKPHYS/node offsets.
- Risks/study notes: many macros assume XKPHYS versus physical addresses explicitly; misuse of address class is an easy bug source. Several behaviors vary by `CONFIG_SGI_IP27`/`IP35`, so only a subset exists on a given platform.
