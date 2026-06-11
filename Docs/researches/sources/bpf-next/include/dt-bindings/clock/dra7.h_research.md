# Research: sources/bpf-next/include/dt-bindings/clock/dra7.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/dra7.h`
Purpose: very large TI DRA7 clockctrl index catalog across many PRCM domains. Important symbols: shared `DRA7_CLKCTRL_INDEX`, per-subdomain rebasing macros (`IPU`, `VPE`, `PCIE`, `GMAC`, `L4PER*`, etc.), and hundreds of module-specific `*_CLKCTRL` constants. Dependencies/integration: used by DRA7 clockctrl/sysc style drivers and DTS to reference PRCM-managed module clocks by register offset index. Risks/study notes: multiple subdomains use different local offsets, so the correct `*_INDEX` macro is part of the ABI; names map directly to register layout rather than abstract clocks.
