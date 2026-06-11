# Research: sources/bpf-next/arch/powerpc/platforms/powermac/udbg_scc.c

Source group: `group-000846-0371127538d5`
Grouped report: `Docs/researches/groups/group-000846-0371127538d5_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powermac/udbg_scc.c`
- Purpose: Serial `udbg` implementation for PowerMac Zilog SCC ports, including real-mode output on PPC64.
- Important symbols/config: `udbg_scc_putc/getc/getc_poll`, `scc_inittab`, `udbg_scc_init()`, and PPC64-only `udbg_init_pmac_realmode()`.
- Dependencies/integration: discovers `escc` and selected channel via OF, computes MMIO address from `reg` plus parent `assigned-addresses`, enables the SCC with `pmac_call_feature(PMAC_FTR_SCC_ENABLE, ...)`, and then installs the global `udbg_*` hooks.
- Risks/study notes: init mutates the static `scc_inittab` baud divisor bytes in place, uses raw MMIO polling with no timeout, and hardcodes real-mode addresses on PPC64. The `linux,stdout-path` handling determines whether existing OF serial settings are preserved or overridden.
