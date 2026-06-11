# Research: sources/bpf-next/include/soc/spacemit/k3-syscon.h

Source group: `group-003847-81d80cbe9517`
Grouped report: `Docs/researches/groups/group-003847-81d80cbe9517_research.md`

## `sources/bpf-next/include/soc/spacemit/k3-syscon.h`
- Purpose: K3 SoC syscon register-offset catalog, similar to K1 but much broader.
- Important symbols: expanded PLL set (`PLL1`..`PLL8`), richer APBC/APMU/DCIU/RCPU/RPMU register offsets, and PLL lock bits `POSR_PLL1_LOCK..PLL8_LOCK`.
- Dependencies: includes local `"ccu.h"` and uses `BIT()`.
- Integration role: hardware map for K3 clock/reset/power-controller drivers built on the same auxiliary/regmap pattern as K1.
- Risks: very large namespace with several register spaces and repeated peripheral classes; copy/paste mistakes across domains are plausible.
- Study notes: compare against K1 to see platform evolution; shared naming suggests common driver patterns with SoC-specific tables.
