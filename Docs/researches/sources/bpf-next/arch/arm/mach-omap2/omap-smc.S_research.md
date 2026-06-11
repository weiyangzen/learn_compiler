# Research: sources/bpf-next/arch/arm/mach-omap2/omap-smc.S

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/omap-smc.S`
- Purpose: low-level ARM secure monitor call trampolines.
- Important symbols: `_omap_smc1`, `omap_smc2`, `omap_smc3`, `omap_modify_auxcoreboot0`, `omap_auxcoreboot_addr`, `omap_read_auxcoreboot0`.
- Dependencies: ARMv7 secure extension, ROM/monitor calling convention using specific registers (`r12`, `r6`, `smc #0/#1`).
- Integration role: provides the binary ABI that higher-level secure code and SMP startup use for monitor/PPA services.
- Risks: register conventions are implicit and firmware-specific; cache/TLB maintenance is minimal and delegated to callers.
