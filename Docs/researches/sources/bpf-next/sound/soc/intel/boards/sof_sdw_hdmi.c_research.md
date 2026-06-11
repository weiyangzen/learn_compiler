# Research: sources/bpf-next/sound/soc/intel/boards/sof_sdw_hdmi.c

Source group: `group-004361-e6c79afffce2`
Grouped report: `Docs/researches/groups/group-004361-e6c79afffce2_research.md`

## `sources/bpf-next/sound/soc/intel/boards/sof_sdw_hdmi.c`
- Purpose: Tiny HDMI helper shim for the generic SoundWire machine driver.
- Important symbols/config: `sof_sdw_hdmi_init()` records the HDMI codec component into `intel_mc_ctx`; `sof_sdw_hdmi_card_late_probe()` validates presence and calls `hda_dsp_hdmi_build_controls()`.
- Dependencies/integration: Uses `asoc_sdw_mc_private` from the SDW utility layer and reuses the same HDA HDMI-control builder as non-SDW SOF drivers.
- Risks/study notes: Assumes the first HDMI init callback captured a valid component; late-probe returns `-EINVAL` if not.
