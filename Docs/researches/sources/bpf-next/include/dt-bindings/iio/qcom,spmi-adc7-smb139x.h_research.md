# Research: sources/bpf-next/include/dt-bindings/iio/qcom,spmi-adc7-smb139x.h

Source group: `group-003731-d9ffb1fff2c2`
Grouped report: `Docs/researches/groups/group-003731-d9ffb1fff2c2_research.md`

## `sources/bpf-next/include/dt-bindings/iio/qcom,spmi-adc7-smb139x.h`
Purpose: SMB139x ADC7 aliases for two charger instances; symbols: `SMB_TEMP`, `ICHG_SMB`, `IIN_SMB` for `SMB139x_1` and `_2`; deps: includes `qcom,spmi-vadc.h`; role: DT channel names for dual SMB139x devices; risk/study note: header depends on `SMB139x_1_SID`/`SMB139x_2_SID` being defined elsewhere, which is a hidden preprocessor dependency.
