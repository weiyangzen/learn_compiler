# Research: sources/bpf-next/sound/soc/fsl/fsl_utils.c

Source group: `group-004354-abb774fee75a`
Grouped report: `Docs/researches/groups/group-004354-abb774fee75a_research.md`

## `sources/bpf-next/sound/soc/fsl/fsl_utils.c`
- Purpose: shared Freescale ASoC helpers for DMA-channel lookup, PLL clock retrieval/reparenting, rate constraint derivation, and PM-safe volatile mixer accessors.
- Important symbols/config:
  - `fsl_asoc_get_dma_channel()` parses an old-style SSI DMA phandle and fabricates `dai->platforms->name`.
  - `fsl_asoc_get_pll_clocks()`, `fsl_asoc_reparent_pll_clocks()`, `fsl_asoc_constrain_rates()` are reused by SAI/SPDIF/XCVR.
  - The `fsl_asoc_get_*` / `put_*` wrappers resume runtime PM before touching volatile mixer-backed registers.
- Dependencies:
  - Clock framework, OF helpers, runtime PM, ASoC core helper functions.
- Integration role:
  - Centralizes small but repeated platform tasks so individual drivers do not duplicate PLL/rate and PM-safe mixer logic.
- Risks:
  - `fsl_asoc_reparent_pll_clocks()` uses `do_div(ratio, 8000)` to choose 8k-vs-11.025k family, which mutates the local `ratio` variable and assumes divisibility tests are sufficient.
  - `fsl_asoc_get_dma_channel()` writes into `dai->platforms->name`; callers must already have allocated/populated that structure.
- Study notes:
  - The PM-safe mixer wrappers intentionally squash positive “changed” returns to `0` for volatile controls to suppress control-event noise.
