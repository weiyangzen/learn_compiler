# Research: sources/bpf-next/drivers/gpu/drm/bridge/adv7511/adv7511_cec.c

Source group: `group-001613-80a06ad0f601`
Grouped report: `Docs/researches/groups/group-001613-80a06ad0f601_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/adv7511/adv7511_cec.c`
- Purpose: CEC adapter support for ADV7511-family devices, including TX result decoding, RX buffer draining, address programming, and bridge CEC hooks.
- Important symbols: `adv7511_cec_irq_process()` interprets CEC-related `irq1` bits and reads RX buffers in hardware-defined timestamp order; `adv7511_cec_enable()`, `adv7511_cec_log_addr()`, `adv7511_cec_transmit()`, and `adv7511_cec_init()` implement the bridge-facing control path.
- Dependencies: media CEC core, DRM HDMI CEC helper callbacks, regmap/I2C subdevice access, optional clock named `"cec"`.
- Integration role: optional extension behind `.hdmi_cec_*` bridge ops; shares the main interrupt path with HPD/DDC handling.
- Risks: several regmap read failures are silently ignored after best-effort handling; CEC initialization degrades non-fatally to “disabled” for most DT/clock errors except probe defer.
- Study notes: RX ordering logic is important: the hardware exposes “oldest/second/third” metadata separately from physical buffer indices.
