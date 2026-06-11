# Research: sources/bpf-next/include/dt-bindings/iio/qcom,spmi-adc7-pm7325.h

Source group: `group-003731-d9ffb1fff2c2`
Grouped report: `Docs/researches/groups/group-003731-d9ffb1fff2c2_research.md`

## `sources/bpf-next/include/dt-bindings/iio/qcom,spmi-adc7-pm7325.h`
Purpose: PM7325-specific ADC7 channel aliases; symbols: fixed `PM7325_SID`-qualified macros built from base `ADC7_*` IDs, including pull-up variants and `GPIO4_DIV3`; deps: includes `qcom,spmi-vadc.h`; role: DT-friendly PMIC-local channel constants; risk/study note: `PM7325_SID` is overrideable before include, so build-order can intentionally retarget the namespace.
