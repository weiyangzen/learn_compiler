# Research: sources/bpf-next/drivers/cdx/controller/mcdi_functions.c

Source group: `group-001081-23f76bf31dbd`
Grouped report: `Docs/researches/groups/group-001081-23f76bf31dbd_research.md`

## `sources/bpf-next/drivers/cdx/controller/mcdi_functions.c`
- Purpose: typed wrappers around CDX-specific MCDI commands.
- Important symbols: enumeration helpers `cdx_mcdi_get_num_buses()`, `cdx_mcdi_get_num_devs()`, device config fetch `cdx_mcdi_get_dev_config()`, bus control `cdx_mcdi_bus_enable()` / `cdx_mcdi_bus_disable()`, device control `cdx_mcdi_reset_device()`, `cdx_mcdi_bus_master_enable()`, `cdx_mcdi_msi_enable()`, and MSI write `cdx_mcdi_write_msi()`.
- Dependencies: generic `cdx_mcdi_rpc()`, protocol offsets/macros from `mc_cdx_pcol.h`, `struct cdx_dev_params`.
- Integration role: converts raw firmware replies into Linux-side `cdx_dev_params`, especially MMIO resources, requester IDs, and MSI counts used by the bus core.
- Risks: `cdx_mcdi_get_dev_config()` requires exact `OUT_V2_LEN`; older firmware speaking the shorter V1 layout would fail here; resource extraction assumes fixed four MMIO regions and increments `res_count` without visible bound checks beyond array size.
- Study notes: this file is the easiest place to understand the firmware-visible controller ABI in concrete terms.
