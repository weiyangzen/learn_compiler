# Research: sources/bpf-next/drivers/iio/adc/qcom-pm8xxx-xoadc.c

Source group: `group-001934-86df434ddee7`
Grouped report: `Docs/researches/groups/group-001934-86df434ddee7_research.md`

## `sources/bpf-next/drivers/iio/adc/qcom-pm8xxx-xoadc.c`
- Qualcomm PM8xxx “XOADC” driver for several older PMIC variants (`pm8018`, `pm8038`, `pm8058`, `pm8921`). It exposes DT-declared channels through IIO and calibrates both absolute and ratiometric measurement graphs at probe time.
- Important configuration is encoded in large variant-specific `xoadc_channel` tables plus `struct xoadc_variant`, which capture AMUX selection, premux/prescale bits, prescale ratios, channel type, and scale function.
- Conversion flow is centered on `pm8xxx_read_channel_rsv()`: select AMUX/premux, program RSV/ratiometric reference, configure decimation, enable arbiter, trigger, wait for IRQ completion, and read `ADC_ARB_USRP_DATA0/1`. `pm8xxx_calibrate_device()` then builds the `vadc_linear_graph` entries from required reference channels.
- DT child nodes must provide `reg = <pre_scale_mux amux_channel>` and can optionally set `qcom,ratiometric` and `qcom,decimation`. Probe also requires a parent regmap, a `xoadc-ref` regulator, and an IRQ.
- Scaling and DT decoding depend on `qcom-vadc-common` (`qcom_vadc_scale()`, `qcom_vadc_decimation_from_dt()`), making this file the hardware transport/configuration layer rather than the conversion-math owner.
- Risks/study notes: `struct pm8xxx_chan_info.amux_ip_rsv` is described and later consumed, but this file never initializes it from either DT or `hwchan->amux_ip_rsv`; normal ratiometric reads therefore look likely to use zeroed/default RSV state. Comments repeatedly note incomplete vendor documentation and “needs testing”, so channel tables are partially reconstructed rather than authoritative.
