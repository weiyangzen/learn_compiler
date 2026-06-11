# Research: sources/bpf-next/include/linux/soc/pxa/mfp.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/pxa/mfp.h`
- Purpose: full PXA/MMP multi-function pin (MFP) numbering, configuration encoding, and optional runtime configuration API.
- Important symbols: huge pin-number enum, `mfp_cfg_t` bitfield layout, macros for AF/drive/LPM/pull encoding, convenience builders `MFP_CFG*`, address-map helpers, and runtime APIs `mfp_init_*`, `mfp_read/write`, `mfp_config*`.
- Dependencies/integration: when `CONFIG_PXA3xx` or `CONFIG_ARCH_MMP` is enabled, platform code can map pin numbers to MFPR register offsets and batch program them.
- Risks/study notes: the 32-bit config encoding is effectively an ABI between board code and pinctrl-like low-level code. The enum mixes literal GPIO numbering with SoC-specific named pins, so cross-SoC reuse must be careful.
