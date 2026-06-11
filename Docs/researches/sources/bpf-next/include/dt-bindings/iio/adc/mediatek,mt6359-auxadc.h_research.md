# Research: sources/bpf-next/include/dt-bindings/iio/adc/mediatek,mt6359-auxadc.h

Source group: `group-003731-d9ffb1fff2c2`
Grouped report: `Docs/researches/groups/group-003731-d9ffb1fff2c2_research.md`

## `sources/bpf-next/include/dt-bindings/iio/adc/mediatek,mt6359-auxadc.h`
Purpose: MT6359 AUXADC channel IDs; symbols: temperature rails plus `VBAT` and `IBAT`; deps: none; role: DT channel selection for PMIC ADC clients; risk/study note: this header drops some channels present in MT6358, so reuse across PMICs is unsafe.
