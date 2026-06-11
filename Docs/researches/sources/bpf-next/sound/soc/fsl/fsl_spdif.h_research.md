# Research: sources/bpf-next/sound/soc/fsl/fsl_spdif.h

Source group: `group-004354-abb774fee75a`
Grouped report: `Docs/researches/groups/group-004354-abb774fee75a_research.md`

## `sources/bpf-next/sound/soc/fsl/fsl_spdif.h`
- Purpose: S/PDIF register map, bit definitions, format/rate masks, and small enums/constants consumed by `fsl_spdif.c`.
- Important symbols/config:
  - `REG_SPDIF_*` register layout, including extended 192-bit channel-status windows.
  - SCR/SRPC/SIE/STC field macros for FIFO behavior, DMA enable, raw capture mode, DPLL gain/clock source, TX clock source/dividers.
  - `enum spdif_txrate` defines indexed playback rates for cached divider tables.
  - `FSL_SPDIF_RATES_*` and `FSL_SPDIF_FORMATS_*` encode the exported ALSA capabilities.
- Dependencies:
  - ALSA PCM format/rate flags and kernel bit macros.
- Integration role:
  - This header is effectively the hardware-programming contract for `fsl_spdif.c`.
- Risks:
  - Many fields are raw shifts/masks without typed wrappers; correctness depends on careful pairing in the C file.
  - `REG_SPDIF_SIS` and `REG_SPDIF_SIC` alias the same offset for read-vs-write semantics; callers must respect access direction.
- Study notes:
  - Capture format support is intentionally narrow by default (`S24_LE` only) and widened only when raw capture mode is enabled.
