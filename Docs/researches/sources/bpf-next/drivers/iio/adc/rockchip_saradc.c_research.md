# Research: sources/bpf-next/drivers/iio/adc/rockchip_saradc.c

Source group: `group-001934-86df434ddee7`
Grouped report: `Docs/researches/groups/group-001934-86df434ddee7_research.md`

## `sources/bpf-next/drivers/iio/adc/rockchip_saradc.c`
- Rockchip SAR ADC driver supporting several SoC generations through `struct rockchip_saradc_data`. It exposes direct reads and a triggered buffer, with variant-specific register programming for v1 and v2 controller blocks.
- Variant tables select channel layouts, resolution, default ADC clock, and callbacks for `start`, `read`, and optional `power_down`. v2 hardware uses reset + per-channel data registers; v1 uses a simpler single-result register and explicit power-down.
- `rockchip_saradc_conversion()` serializes single conversions with a completion signaled by `rockchip_saradc_isr()`. `read_raw` reports raw samples and scale derived from the live `vref` regulator voltage and per-channel `realbits`.
- Probe wires clocks, optional reset, vref regulator, IRQ, triggered-buffer support, and a regulator notifier that updates `uv_vref` on voltage-change events. OF matching selects among classic SARADC, RK3066 TSADC-style, RK3399, RK3528, RK3562, RK3568, and RK3588 data tables.
- Integration role is broader than plain direct reads: the triggered handler iterates active channels and pushes a timestamped scan, so the device can feed buffered consumers.
- Risks/study notes: buffer scans are assembled by sequential single-channel conversions, not simultaneous sampling. Suspend/resume manually toggles clocks and regulator even though probe acquires some resources via always-enabled devm helpers, so lifecycle assumptions deserve scrutiny when debugging power behavior.
