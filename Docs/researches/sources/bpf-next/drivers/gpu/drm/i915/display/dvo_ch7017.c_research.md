# Research: sources/bpf-next/drivers/gpu/drm/i915/display/dvo_ch7017.c

Source group: `group-001644-c20453cb184c`
Grouped report: `Docs/researches/groups/group-001644-c20453cb184c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/dvo_ch7017.c`
- Purpose: i915 DVO driver for Chrontel CH7017/7018/7019 LVDS/TV encoder chips over I2C.
- Important symbols/config: chip detect reads `CH7017_DEVICE_ID`; mode set programs LVDS PLL, output channel selection, active-pixel/line registers, and power-down bits based on pixel clock and assumed dual-channel high-clock policy.
- Dependencies: `intel_dvo_device` abstraction, I2C transfers, DRM debug logging.
- Integration role: one concrete backend in the legacy DVO encoder framework.
- Risks/study notes: TV/VGA outputs are explicitly powered down and unsupported; dual-channel detection is hardcoded as “assume yes for now” in one path; detect always reports connected after init succeeds.
