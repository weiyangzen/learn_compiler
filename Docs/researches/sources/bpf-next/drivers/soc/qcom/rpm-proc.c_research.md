# Research: sources/bpf-next/drivers/soc/qcom/rpm-proc.c

Source group: `group-003292-1fbd472e4e92`
Grouped report: `Docs/researches/groups/group-003292-1fbd472e4e92_research.md`

## `sources/bpf-next/drivers/soc/qcom/rpm-proc.c`
- Purpose: lightweight container driver for an RPM processor/subsystem node; optionally registers an SMD edge, then populates child devices.
- Important symbols/configuration: probe looks for child node `smd-edge`, calls `qcom_smd_register_edge()`, then `devm_of_platform_populate()`. Driver data stores the optional edge for teardown.
- Dependencies: qcom SMD edge API, OF child population, platform bus.
- Integration role: binds the RPM subsystem node and instantiates contained transport/peripheral drivers in the correct hierarchy.
- Risks: minimal logic; main failure mode is partial init if child population fails after edge registration, which is explicitly unwound.
- Study notes: this file is a glue driver, not a protocol implementation. It is arch-init registered, so it appears early.
