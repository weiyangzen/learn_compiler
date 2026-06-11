# Research: sources/bpf-next/drivers/media/i2c/adv748x/adv748x-hdmi.c

Source group: `group-002129-fccdfc6b5355`
Grouped report: `Docs/researches/groups/group-002129-fccdfc6b5355_research.md`

## `sources/bpf-next/drivers/media/i2c/adv748x/adv748x-hdmi.c`
- Purpose: ADV748X HDMI receiver/component-processor subdevice for DV timings handling, input signal detection, EDID storage/programming, RGB output formatting, and HDMI-side controls including internal test patterns.
- Important symbols/configuration: `adv748x_hdmi_video_standards[]` maps known timings to `vid_std`/`v_freq`; `adv748x_hdmi_query_dv_timings()` reconstructs timings from hardware registers; `adv748x_hdmi_set_video_timings()` also adjusts DE offsets for 720p/1080 modes; controls expose brightness/contrast/saturation/hue/test-pattern through CP registers; EDID support stores up to 4 blocks.
- Dependencies/integration: depends on `adv748x.h` for page helpers and on V4L2 DV timings/EDID APIs; integrates as a sink/source subdevice linked internally to TXA and capable of pushing pixel-rate updates to the downstream CSI-2 subdevice.
- Risks/study notes: no interrupt-driven hotplug/timing update path is implemented, so queried timings are sampled/persisted opportunistically; EDID programming is limited to manual cache + repeater-page writes; pattern-generator mode short-circuits timing queries to return programmed timings instead of measured ones.
