# Research: sources/bpf-next/drivers/soc/fsl/dpio/dpio-driver.c

Source group: `group-003286-74b610b5932a`
Grouped report: `Docs/researches/groups/group-003286-74b610b5932a_research.md`

## `sources/bpf-next/drivers/soc/fsl/dpio/dpio-driver.c`
- Purpose: FSL MC bus driver that discovers DPIO objects, configures them via MC commands, maps portal memory, creates the runtime `dpaa2_io` object, and wires interrupts/CPU affinity.
- Important symbols: `struct dpio_priv`; `dpaa2_dpio_get_cluster_sdest()` encodes SoC-specific stash-destination policy using `soc_device_match`; `dpaa2_dpio_probe()` sequences portal allocation, `dpio_open/reset/get_attributes/enable`, CPU assignment, memory mapping, IRQ allocation, and `dpaa2_io_create()`.
- Dependencies/integration: depends on MC bus/device APIs, the service layer in `dpio-service.c`, portal code in `qbman-portal.c`, and SoC family strings published by `guts.c`.
- Risks: `cpus_unused_mask` is a simple global allocator over online CPUs and rejects more DPIOs than CPUs; stashing-destination selection hard-fails unknown SoC families only by logging and skipping; error unwinding is nontrivial and one label ordering (`err_dpaa2_io_create` before unregister) is worth checking when reading.
- Study notes: region-count split determines whether CENA mapping uses WC classic mapping or WB DDR-backed mode.
