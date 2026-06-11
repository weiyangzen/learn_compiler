# Research: sources/bpf-next/include/dt-bindings/iio/adi,ad5592r.h

Source group: `group-003731-d9ffb1fff2c2`
Grouped report: `Docs/researches/groups/group-003731-d9ffb1fff2c2_research.md`

## `sources/bpf-next/include/dt-bindings/iio/adi,ad5592r.h`
Purpose: AD5592R channel mode and off-state enums; symbols: `ADC/DAC/DAC_AND_ADC/GPIO`, plus off-state pull/down/output/tristate options; deps: none; role: DT configuration of multifunction channel roles; risk/study note: `CH_MODE_GPIO` jumps to `8`, so modes are encoded fields, not just ordinal sequence.
