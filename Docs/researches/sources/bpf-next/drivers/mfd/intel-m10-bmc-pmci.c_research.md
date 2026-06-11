# Research: sources/bpf-next/drivers/mfd/intel-m10-bmc-pmci.c

Source group: `group-002290-f3c9eac0a4b1`
Grouped report: `Docs/researches/groups/group-002290-f3c9eac0a4b1_research.md`

## `sources/bpf-next/drivers/mfd/intel-m10-bmc-pmci.c`
Purpose: DFL/PMCI transport for MAX10 BMC on N6000-class hardware, using indirect MMIO register access plus flash bulk read/write helpers.  
Important symbols/configuration: indirect bridge ops `indirect_reg_read/write()`, flash helpers `pmci_flash_bulk_read/write()`, host-MUX control `m10bmc_pmci_set_flash_host_mux()`, `m10bmc_pmci_flash_bulk_ops`, and platform descriptor `m10bmc_pmci_n6000`.  
Dependencies/integration: depends on DFL (`struct dfl_device`), regmap with custom bus ops, the shared core via `m10bmc_dev_init()`, and subdevices `"n6000bmc-hwmon"` / `"n6000bmc-sec-update"`.  
Risks/study notes: flash path is concurrency-sensitive (`flash_mutex`, `flash_busy`) and timeout-heavy; there is explicit cleanup only for the mutex, so understanding devm ownership is important.
