# Research: sources/bpf-next/drivers/remoteproc/pru_rproc.c

Source group: `group-003135-d6bf4b6426bd`
Grouped report: `Docs/researches/groups/group-003135-d6bf4b6426bd_research.md`

## `sources/bpf-next/drivers/remoteproc/pru_rproc.c`
- Purpose: TI PRU/RTU/Tx_PRU remoteproc driver with client-oriented acquisition API, PRU-specific ELF loading/parsing, optional interrupt-map section handling, debugfs support, and PRUSS memory/register control.
- Important symbols/config: `struct pru_rproc` ties PRUSS parent, memory regions (`iram`, `control`, `debug`), firmware override state, custom IRQ mappings, and debug state; exported APIs `pru_rproc_get/put`, `pru_rproc_set_ctable`; custom loader `pru_rproc_load_elf_segments()` distinguishes IRAM vs DRAM and uses 4-byte-safe copies on K3; custom parser `pru_rproc_parse_fw()` loads standard resource table and caches optional `.pru_irq_map`.
- Dependencies/integration: depends on parent PRUSS driver (`struct pruss`, `pruss_cfg_*`), DT `ti,prus`, optional per-client `ti,pruss-gp-mux-sel` and `firmware-name`, remoteproc core, and IRQ domain mapping via PRUSS INTC child node.
- Risks/study notes: PRU ownership is exclusive via `client_np` and sysfs becomes read-only while leased; address spaces are split, so generic `da_to_va` intentionally exposes only data memories while loader uses private IRAM translation; `.pru_irq_map` is validated only at start time and mapping is disposed on stop; K3 IRAM writes require strict 4-byte alignment/count in `pru_rproc_memcpy()`.
