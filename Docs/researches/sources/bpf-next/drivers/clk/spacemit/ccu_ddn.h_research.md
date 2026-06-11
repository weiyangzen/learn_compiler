# Research: sources/bpf-next/drivers/clk/spacemit/ccu_ddn.h

Source group: `group-001182-d5d6afad7206`
Grouped report: `Docs/researches/groups/group-001182-d5d6afad7206_research.md`

## `sources/bpf-next/drivers/clk/spacemit/ccu_ddn.h`
Purpose: type definitions and macros for declaring DDN clocks.

Important symbols/configuration: `struct ccu_ddn` extends `ccu_common` with numerator/denominator masks/shifts and `pre_div`; `CCU_DDN_DEFINE` generates a static clock instance with computed bitmasks; `CCU_DDN_INIT` binds it to `spacemit_ccu_ddn_ops`.

Dependencies: Linux bitops/CCF and `ccu_common.h`.

Integration role: declaration-side metaprogramming layer used heavily by K1/K3 to create DDN clocks without handwritten structs.

Risks/study notes: macro users must provide correct shift/width pairs because masks are derived mechanically; `pre_div` is a raw integer field, so a bad value silently skews rates.
