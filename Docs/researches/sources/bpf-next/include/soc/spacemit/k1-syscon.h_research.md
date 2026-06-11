# Research: sources/bpf-next/include/soc/spacemit/k1-syscon.h

Source group: `group-003847-81d80cbe9517`
Grouped report: `Docs/researches/groups/group-003847-81d80cbe9517_research.md`

## `sources/bpf-next/include/soc/spacemit/k1-syscon.h`
- Purpose: K1 SoC syscon register-offset catalog for clocks, resets, PLLs, and peripheral gates.
- Important symbols: large sets of offsets grouped by APBS, MPMU, APBC, APMU, RCPU, RCPU2, and APBC2; notable lock bits like `POSR_PLL1_LOCK..PLL3_LOCK`.
- Dependencies: includes local `"ccu.h"` and relies on `BIT()`.
- Integration role: canonical address map used by K1 clock/reset drivers to program syscon-backed gates and PLL status.
- Risks: offset-only header with many similarly named domains; confusing block base selection in callers is the main hazard.
- Study notes: best read by bus/power domain grouping rather than linearly.
