# Research: sources/bpf-next/include/dt-bindings/iio/qcom,spmi-adc7-pm8350.h

Source group: `group-003731-d9ffb1fff2c2`
Grouped report: `Docs/researches/groups/group-003731-d9ffb1fff2c2_research.md`

## `sources/bpf-next/include/dt-bindings/iio/qcom,spmi-adc7-pm8350.h`
Purpose: PM8350 ADC7 aliases parameterized by runtime `sid`; symbols: function-like macros for base, pull-up, divider, and `VPH_PWR` channels; deps: includes `qcom,spmi-vadc.h`; role: reusable DT constants when the same PMIC can appear at multiple SIDs; risk/study note: unlike fixed-SID headers, this one pushes SID selection to the call site.
