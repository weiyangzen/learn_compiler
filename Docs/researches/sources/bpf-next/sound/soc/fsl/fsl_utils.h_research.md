# Research: sources/bpf-next/sound/soc/fsl/fsl_utils.h

Source group: `group-004354-abb774fee75a`
Grouped report: `Docs/researches/groups/group-004354-abb774fee75a_research.md`

## `sources/bpf-next/sound/soc/fsl/fsl_utils.h`
- Purpose: declarations and small control-construction macros shared across Freescale ASoC drivers.
- Important symbols/config:
  - `DAI_NAME_SIZE` for legacy platform-name synthesis.
  - Declarations for DMA, PLL, and rate-constraint helpers.
  - Custom control macros:
    - `FSL_ASOC_SINGLE_XR_SX_EXT_RO`
    - `FSL_ASOC_SINGLE_EXT`
    - `FSL_ASOC_ENUM_EXT`
  - PM-safe volatile control accessors declared for reuse.
- Dependencies:
  - ASoC control/mixer infrastructure types and macros.
- Integration role:
  - The timestamp control blocks in SAI/XCVR rely on these helper macros and PM-safe getters/setters.
- Risks:
  - Macros construct compound literals stored via `private_value`; standard ASoC pattern, but callers must use matching `.info/.get/.put` handlers.
- Study notes:
  - This header is small but explains why Freescale drivers use custom `*_EXT` control macros instead of plain `SOC_*` helpers.
