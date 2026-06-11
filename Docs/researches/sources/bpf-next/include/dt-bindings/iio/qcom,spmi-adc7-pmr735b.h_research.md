# Research: sources/bpf-next/include/dt-bindings/iio/qcom,spmi-adc7-pmr735b.h

Source group: `group-003731-d9ffb1fff2c2`
Grouped report: `Docs/researches/groups/group-003731-d9ffb1fff2c2_research.md`

## `sources/bpf-next/include/dt-bindings/iio/qcom,spmi-adc7-pmr735b.h`
Purpose: PMR735B ADC7 aliases; symbols: same shape as PMR735A but default SID `5`; deps: includes `qcom,spmi-vadc.h`; role: separate PMIC instance namespace; risk/study note: identical channel repertoire with different SID means copy-paste mistakes silently target the wrong device.
