# Research: sources/bpf-next/drivers/iio/adc/gehc-pmc-adc.c

Source group: `group-001931-56530236ece0`
Grouped report: `Docs/researches/groups/group-001931-56530236ece0_research.md`

## `sources/bpf-next/drivers/iio/adc/gehc-pmc-adc.c`
- Purpose: GE HealthCare PMC ADC I2C driver exposing 16 voltage and 16 current processed channels, where firmware already returns values in mV/mA.
- Key symbols/config: command protocol is tiny (`PMC_ADC_CMD_REQUEST_PROTOCOL_VERSION`, per-channel read command macros); `pmc_adc_fwnode_xlate()` maps firmware references by `(type, channel)` tuple using dt-binding enums.
- Integration/deps: uses bulk-enabled regulators `vdd/vdda/vddio/vref`, optional enabled `"osc"` clock, SMBus byte/word accesses, OF match `"gehc,pmc-adc"`, and I2C ID `"pmc-adc"`.
- Risks/study notes: probe hard-fails unless protocol version byte equals `0x01`; no raw/scale interface is exposed, only `IIO_CHAN_INFO_PROCESSED`; there is no explicit locking, so concurrent I2C reads rely on adapter serialization and device tolerance.
