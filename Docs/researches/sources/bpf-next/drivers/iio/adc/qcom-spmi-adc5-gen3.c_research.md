# Research: sources/bpf-next/drivers/iio/adc/qcom-spmi-adc5-gen3.c

Source group: `group-001934-86df434ddee7`
Grouped report: `Docs/researches/groups/group-001934-86df434ddee7_research.md`

## `sources/bpf-next/drivers/iio/adc/qcom-spmi-adc5-gen3.c`
- Qualcomm SPMI ADC5 Gen3 driver using SDAM-backed handshakes and PBS-managed conversion requests. It also exports helper APIs for sibling drivers and optionally spawns an auxiliary thermal-monitor device.
- `struct adc5_chip` owns common device data, channel properties, IIO channel specs, completion/locking, and optional TM integration (`handler`, `tm_aux`). Child-node parsing fills `adc5_channel_common_prop` fields such as virtual SID/channel, decimation, prescale, settle time, averaging, calibration mode, and TM participation.
- Immediate conversions go through `adc5_gen3_do_conversion()`: wait for handshake readiness via `adc5_gen3_poll_wait_hs()`, write config registers in `adc5_gen3_configure()`, wait for interrupt completion, read result with `adc5_gen3_read_voltage_data()`, then clear EOC using `adc5_gen3_status_clear()`.
- The IRQ handler is richer than older Qualcomm ADC drivers: it inspects `STATUS1`/`EOC_STS`, clears conversion faults, completes direct-read requests for preconfigured channel 0, and forwards threshold-monitor events by invoking the registered auxiliary callback.
- Integration relies on `qcom-adc5-gen3-common.h`, `qcom_vadc_common` scaling helpers (`qcom_adc5_hw_scale()`), auxiliary bus support, and DT child nodes describing channels under a multi-SDAM parent.
- Risks/study notes: the static `adc5_gen3_chans_pmic[]` table marks `ADC5_GEN3_USB_SNS_V_16` and `ADC5_GEN3_VIN_DIV16_MUX` as `IIO_TEMP` while using default voltage scaling, which is visibly suspicious. Probe logs TM auxiliary creation failure but does not abort, so direct ADC reads can work while TM integrations silently remain unavailable.
