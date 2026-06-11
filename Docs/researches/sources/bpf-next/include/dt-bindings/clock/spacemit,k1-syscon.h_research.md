# Research: sources/bpf-next/include/dt-bindings/clock/spacemit,k1-syscon.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/spacemit,k1-syscon.h`
Purpose: large multi-domain ID ABI for SpacemiT K1 syscon/CCU clocks and resets. Important symbols: distinct banks for APBS PLL clocks, MPMU clocks/resets, APBC clocks/resets, APMU clocks/resets, plus RCPU/APBC2 reset blocks; many `*_BUS` siblings expose functional-vs-bus clock splits. Dependencies/integration: DT consumers must know which provider bank a given ID belongs to; this header is the shared contract between DTS and K1 clock/reset drivers. Risks/study: identical macro names such as `CLK_PLL1` are reused across banks only because they live in comments-separated provider contexts, so mixing banks in bindings or driver tables is easy to get wrong.
