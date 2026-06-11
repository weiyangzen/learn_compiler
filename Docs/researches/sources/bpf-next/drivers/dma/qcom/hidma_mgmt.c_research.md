# Research: sources/bpf-next/drivers/dma/qcom/hidma_mgmt.c

Source group: `group-001269-05daa71c52b1`
Grouped report: `Docs/researches/groups/group-001269-05daa71c52b1_research.md`

## `sources/bpf-next/drivers/dma/qcom/hidma_mgmt.c`
- Purpose: management/configuration driver for HIDMA hardware-wide QoS and transaction tuning, separate from the per-channel DMAEngine driver.
- Important symbols/configuration: module params for max burst sizes and max outstanding transactions; register offsets for QoS/config/version/reset timeout; validation in `hidma_mgmt_setup()` enforces power-of-two burst sizes 128..1024 and channel weight/priority ranges.
- Dependencies: ACPI/device properties, runtime PM, shared management header/API in `hidma_mgmt.h`.
- Integration role: `hidma_mgmt_probe()` reads platform defaults, optionally overrides them from module params, programs controller-wide knobs, starts hardware by setting `HIDMA_CFG_OFFSET`, and creates sysfs control surface via `hidma_mgmt_init_sys()`.
- Risks: sysfs and module-parameter overrides mutate live hardware by calling `hidma_mgmt_setup()` directly; there is no visible rollback for the final `HIDMA_CFG_OFFSET` enable if later sysfs init fails.
- Study notes: this file is not a DMAEngine provider; it exists to program the shared engine around the actual data-mover channels handled by `hidma.c`.
