# Research: sources/bpf-next/drivers/gpu/drm/sti/sti_hda.c

Source group: `group-001805-9b73486ffa3b`
Grouped report: `Docs/researches/groups/group-001805-9b73486ffa3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sti/sti_hda.c`
Implements the HD analog output as a bridge plus connector with a table of explicitly supported modes and AWG microcode. `hda_supported_modes[]` is the key configuration surface: each mode couples a `drm_display_mode`, AWG instruction array, and video category (`VID_ED`, `VID_HD_74M`, etc.). `sti_hda_set_mode()` derives `clk_hddac` and `clk_pix` rates from the selected category; `sti_hda_pre_enable()` chooses filter coefficients, enables DACs/clocks, programs scaler/sampler/AWG, then enables async AWG. Bind finds a DAC encoder and exports the supported-mode list directly rather than via EDID. Dependencies: bridge/connector APIs, clock control, optional `video-dacs-ctrl` MMIO window. Risks: mode support is whitelist-only; unsupported categories log and return after partially enabling clocks if call paths are not careful.
