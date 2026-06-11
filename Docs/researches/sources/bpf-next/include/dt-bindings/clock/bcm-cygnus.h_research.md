# Research: sources/bpf-next/include/dt-bindings/clock/bcm-cygnus.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/bcm-cygnus.h`
Purpose: Broadcom Cygnus DT clock channel IDs for multiple PLL blocks. Important symbols: separate namespaces for `GENPLL`, `LCPLL0`, `MIPIPLL`, `ASIU`, and `AUDIOPLL`. Dependencies/integration: used by the Broadcom clock driver where each PLL/provider exports channel IDs relative to its own block. Risks/study notes: several namespaces restart at `0`, so the provider phandle selects the namespace; many `*_UNUSED` channels are ABI-reserved and should not be repurposed.
