# Research: sources/bpf-next/drivers/regulator/qcom_rpm-regulator.c

Source group: `group-003130-91337f370f77`
Grouped report: `Docs/researches/groups/group-003130-91337f370f77_research.md`

## `sources/bpf-next/drivers/regulator/qcom_rpm-regulator.c`
- Purpose: older Qualcomm RPM regulator driver using packed word requests sent through `qcom_rpm_write()` rather than RPMh. It exposes regulators from several PMIC generations through a template-and-instance model.
- Important symbols: `struct request_member` describes bitfield packing; `struct rpm_reg_parts` defines the layout for each regulator class; `struct qcom_rpm_reg` stores the shadow request words (`val[]`), cached voltage, enable state, and capability flags for force-mode encodings.
- Request flow: `rpm_reg_write()` mutates the shadow request buffer and immediately sends it to `QCOM_RPM_ACTIVE_STATE`. Voltage regulators encode enable/disable by writing the voltage field to a nonzero or zero value; switch/NCP types use `enable_state`.
- Integration/config: `rpm_reg_of_parse()` programs DT-controlled options like `bias-pull-down`, `qcom,switch-mode-frequency`, `qcom,power-mode-hysteretic`, and `qcom,force-mode` into the cached request image before registration. Large `rpm_*_regulators[]` tables map DT names to RPM resource IDs and template descriptors.
- Dependencies: regulator core, DT regulator parsing, `linux/mfd/qcom_rpm.h`, and dt-bindings for force-mode values and RPM resource IDs.
- Risks: the driver relies on cached software state and does not read back hardware state. `uV` defaults to zero in duplicated templates, so enabling a voltage regulator before any voltage has been selected would write 0 unless higher layers preconfigure it. Frequency-capable rails hard-fail probe if `qcom,switch-mode-frequency` is absent.
- Study notes: the main distinction from the RPMh/SMD drivers is the explicit bitfield packing in `rpm_reg_parts`; understanding a rail means checking both its template (`pm8921_smps`, `pm8058_ncp`, etc.) and the matching `rpm_regulator_data` entry.
