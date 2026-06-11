# Research: sources/bpf-next/drivers/bus/fsl-mc/dprc-driver.c

Source group: `group-001076-254c3f45bf81`
Grouped report: `Docs/researches/groups/group-001076-254c3f45bf81_research.md`

## `sources/bpf-next/drivers/bus/fsl-mc/dprc-driver.c`
- Purpose: active bus-management driver for DPRC containers: discover child objects, add/remove Linux devices, allocate IRQ pools, and react to container change interrupts.
- Important symbols/config: child sync helpers `dprc_remove_devices()` / `dprc_add_new_devices()` / `dprc_scan_objects()`; allocatable-object prioritization (`dpbp/dpmcp/dpcon` first); IRQ setup/teardown via `dprc_setup_irq()`, `enable_dprc_irq()`, `disable_dprc_irq()`; `dprc_probe()` and `dprc_remove()`.
- Dependencies/integration: depends on object APIs in `dprc.c`, resource-pool helpers in `fsl-mc-allocator.c`, MSI support, and generic `fsl_mc_device` add/remove infrastructure; registers as an `fsl_mc_driver` for object type `"dprc"`.
- Risks/study notes: this is the orchestration layer of the fsl-mc bus; interrupt-driven rescans race with object churn and explicitly tolerate `-ENXIO`; cleanup paths are nontrivial and worth tracing with resource ownership in mind.
