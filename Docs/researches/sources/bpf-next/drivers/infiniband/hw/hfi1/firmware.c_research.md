# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/firmware.c

Source group: `group-001981-12cddfab4ddf`
Grouped report: `Docs/researches/groups/group-001981-12cddfab4ddf_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/firmware.c`
- Purpose: firmware acquisition, validation, download, retry policy, chip-resource arbitration, and platform-config parsing for HFI1 ASIC components (8051, fabric SerDes, SBus, PCIe SerDes).
- Important symbols/configuration: firmware names and alternate debug names; global load toggles `fw_8051_load`, `fw_fabric_serdes_load`, `fw_pcie_serdes_load`, `fw_sbus_load`; global firmware state machine `FW_EMPTY/FW_TRY/FW_FINAL/FW_ERR`; CSS header validation structs; chip resource helpers `acquire_chip_resource()`/`release_chip_resource()`.
- Dependencies: Linux firmware API, CRC32, CSR read/write helpers, SBus request protocol, RSA/security CSRs, `hfi1_devdata` chip identity (`icode`, `hfi1_id`, PCI device id), and platform-config metadata definitions from included headers.
- Integration role: `hfi1_firmware_init()` selects filenames and obtains shared firmware blobs once across devices; `load_firmware()` loads fabric/8051 during probe; `load_pcie_firmware()` later loads SBus/PCIe firmware; platform config parsing populates `dd->pcfg_cache` for later field lookups via `get_platform_config_field()`.
- Risks: global cached firmware state is shared across devices and guarded by `fw_mutex`, so ordering/retry behavior matters; resource arbitration spans dual-HFI ASIC sharing and even “other OS” visibility through `ASIC_CFG_SCRATCH`; many timeouts are hardware-facing and failures can leave partially programmed state; non-augmented firmware is intentionally rejected because `r2`/`mu` are unavailable.
- Study notes: the file has two distinct responsibilities: firmware download/security and platform-config parsing. For bring-up analysis, follow `obtain_firmware() -> load_firmware() -> load_8051_firmware()/load_fabric_serdes_firmware()`. For tuning/config analysis, follow `parse_platform_config()` and `get_platform_config_field()`.
