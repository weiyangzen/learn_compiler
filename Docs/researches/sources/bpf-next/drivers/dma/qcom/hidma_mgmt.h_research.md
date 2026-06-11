# Research: sources/bpf-next/drivers/dma/qcom/hidma_mgmt.h

Source group: `group-001269-05daa71c52b1`
Grouped report: `Docs/researches/groups/group-001269-05daa71c52b1_research.md`

## `sources/bpf-next/drivers/dma/qcom/hidma_mgmt.h`
- Purpose: common state and exported setup/sysfs entry points for the HIDMA management driver.
- Important symbols/configuration: `struct hidma_mgmt_dev` stores burst/transaction/QoS settings, decoded HW version, per-channel priority/weight arrays, register mapping, and channel sysfs roots.
- Dependencies: used by `hidma_mgmt.c` and `hidma_mgmt_sys.c`.
- Integration role: acts as the shared mutable configuration object passed into `hidma_mgmt_setup()` and sysfs helpers.
- Risks: direct field mutation is the sysfs update mechanism, so callers rely on `hidma_mgmt_setup()` for validation and rollback.
- Study notes: the header is intentionally small; most semantics live in the implementation files.
