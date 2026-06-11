# Research: sources/bpf-next/drivers/regulator/scmi-regulator.c

Source group: `group-003132-4d4b891def3e`
Grouped report: `Docs/researches/groups/group-003132-4d4b891def3e_research.md`

## `sources/bpf-next/drivers/regulator/scmi-regulator.c`
- Purpose: virtual regulator driver that projects SCMI Voltage Protocol domains into Linux regulator devices.
- Key symbols/config: `scmi_regulator` stores SCMI domain ID plus dynamically built `regulator_desc`; three ops sets cover fixed, linear, and discrete-voltage domains; `scmi_regulator_common_init()` queries SCMI voltage domain info, rejects negative-voltage domains, and configures mappings from `scmi_voltage_info`.
- Dependencies/integration/risk notes: depends on `scmi_protocol.h`, DT `regulators` child nodes with `reg`, and regulator core helpers; probe walks DT children, associates them to SCMI domain numbers, then only registers domains that both exist in firmware and initialize cleanly; notable risks are silent skipping of invalid/unsupported domains, global static `voltage_ops`, and dependence on SCMI protocol guarantees for segmented domains.
