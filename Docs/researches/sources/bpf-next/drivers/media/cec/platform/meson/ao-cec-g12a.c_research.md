# Research: sources/bpf-next/drivers/media/cec/platform/meson/ao-cec-g12a.c

Source group: `group-002100-51e890370f96`
Grouped report: `Docs/researches/groups/group-002100-51e890370f96_research.md`

## `sources/bpf-next/drivers/media/cec/platform/meson/ao-cec-g12a.c`
- Purpose: platform CEC driver for Amlogic G12A/SM1 AO CEC hardware. It wraps the memory-mapped top-level block with a `regmap`, exposes the internal CEC subregister bus through a second synthetic `regmap`, registers a `cec_adapter`, IRQs, notifier, and a custom dual-divider core clock.
- Important symbols: `meson_ao_cec_g12a_device`, `meson_ao_cec_g12a_dualdiv_clk`, `meson_ao_cec_g12a_probe`, `meson_ao_cec_g12a_adap_enable`, `meson_ao_cec_g12a_transmit`, `meson_ao_cec_g12a_irq_thread`; SoC data switch is `meson_ao_cec_g12a_data.ctrl2_setup`, enabled for `"amlogic,meson-sm1-ao-cec"`.
- Dependencies/integration: Linux clk/regmap/platform/interrupt APIs, CEC core and `cec_notifier`, DT phandle to HDMI device, optional reset, `oscin` parent clock. Integration path is `platform_driver` -> `cec_allocate_adapter`/`cec_register_adapter` -> notifier registration to HDMI.
- Risks: `meson_ao_cec_g12a_dualdiv_clk_recalc_rate()` reads `CECB_CLK_CNTL_REG0` twice instead of reading `REG1` the second time, and extracts `M2` using `CECB_CLK_CNTL_M1` instead of `M2`; those look like real rate-calculation bugs. `spinlock_t cec_reg_lock` is initialized but not used because regmap serializes access instead. `device_reset_optional()` return value is ignored.
- Study notes: TX/RX completion is interrupt-driven with per-event mapping to CEC core statuses. Logical address handling always also enables address 15. Hardware enable sequence is reset -> filter/system clock/gated clock -> optional `CECB_CTRL2` tuning -> IRQ mask enable.
