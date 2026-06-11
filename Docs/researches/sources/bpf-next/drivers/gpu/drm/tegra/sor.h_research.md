# Research: sources/bpf-next/drivers/gpu/drm/tegra/sor.h

Source group: `group-001811-7d7ea9cedbe5`
Grouped report: `Docs/researches/groups/group-001811-7d7ea9cedbe5_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/sor.h`
- Purpose: register/bitfield header for the SOR block; this is the hardware-facing ABI used by `sor.c`.
- Important symbols:
  - Core state/power: `SOR_SUPER_STATE*`, `SOR_STATE*`, `SOR_PWR`, `SOR_TEST`.
  - PLL/pad/link control: `SOR_PLL*`, `SOR_DP_PADCTL*`, `SOR_DP_LINKCTL*`, `SOR_DP_CONFIG*`, `SOR_DP_TPG`.
  - HDMI/audio/infoframes: `SOR_HDMI_*`, `SOR_AUDIO_*`, `SOR_INT_*`.
  - Timing/XBAR/PWM/debug: `SOR_HEAD_STATE*`, `SOR_XBAR_*`, `SOR_PWM_*`, `SOR_CRC*`.
- Dependencies: pure macro header; consumed primarily by `sor.c`.
- Integration role: centralizes bit encodings so `sor.c` can mix generic register names with SoC-specific base offsets from `struct tegra_sor_regs`.
- Risks:
  - Macro-heavy register programming is easy to misuse; several masks/encodings assume caller clears fields first.
  - Some register semantics are unclear even in comments (`SOR_PLL1_LOADADJ_MASK` marked “read-only bit?”), so the header should not be treated as fully authoritative documentation.
- Study notes:
  - Pair this file with `tegra_sor_regs` in `sor.c`: symbolic register IDs are stable, but actual offsets vary by SoC generation.
  - Audio/infoframe macros are especially useful for following IRQ-driven HDA enable/disable flow.
