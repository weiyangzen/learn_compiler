# Research: sources/bpf-next/arch/mips/include/asm/sn/launch.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/sn/launch.h`
- Purpose: describes the per-CPU launch mailbox used by the master processor to start slave work on SGI SN systems.
- Important symbols: `launch_t`, `LAUNCH_MAGIC`, state values, field offsets for assembly, and PROM entry-point macros (`LAUNCH_SLAVE`, `LAUNCH_WAIT`, `LAUNCH_POLL`, `LAUNCH_LOOP`, `LAUNCH_FLASH`).
- Integration: central to secondary CPU bring-up and PROM-mediated CPU control on IP27.
- Risks/study notes: correctness depends on complement-address validation (`call_addr_c`) and fixed low-memory placement. The structure is padded to a PROM-defined size, so layout is fixed ABI.
