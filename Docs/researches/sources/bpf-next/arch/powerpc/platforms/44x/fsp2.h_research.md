# Research: sources/bpf-next/arch/powerpc/platforms/44x/fsp2.h

Source group: `group-000840-92a27ab16c79`
Grouped report: `Docs/researches/groups/group-000840-92a27ab16c79_research.md`

## `sources/bpf-next/arch/powerpc/platforms/44x/fsp2.h`
Purpose: hardware register definition header for FSP2/476fpe platform internals: CMU, PLB bridges, L2 controller, DDR controller, and helper access macros.
Key symbols/config: large sets of `DCRN_*`, `L2*`, `CMUN_*`, DDR scrub/ECC constants, CRCS bitfields, macros `mtcmu/mfcmu/mtl2/mfl2`.
Dependencies/integration: consumed by `fsp2.c` and any other low-level FSP2 code needing DCR/L2 indirect register access.
Risks/study notes: pure register ABI surface; duplicate-looking constants and dense magic numbers make it easy to misprogram hardware if documentation alignment drifts.
