# Research: sources/bpf-next/drivers/scsi/pm8001/pm8001_ctl.c

Source group: `group-003250-3111ca8bafd4`
Grouped report: `Docs/researches/groups/group-003250-3111ca8bafd4_research.md`

## `sources/bpf-next/drivers/scsi/pm8001/pm8001_ctl.c`
- **Purpose:** Exposes PM8001 controller state through SCSI host sysfs attributes and implements privileged firmware/NVMD update entry points. This is the driver’s control-plane surface for inspection, diagnostics, log scraping, and flash operations.
- **Important symbols/config:** `DEVICE_ATTR*` entries such as `interface_rev`, `fw_version`, `logging_level`, `fatal_log`, `update_fw`, `ctl_mpi_state`; `pm8001_host_attrs`/`pm8001_host_groups` register the sysfs ABI. Chip-family branching is pervasive via `pm8001_ha->chip_id == chip_8001`, selecting `main_cfg_tbl.pm8001_tbl` vs `pm80xx_tbl`.
- **Dependencies:** Uses kernel sysfs/device APIs, firmware loader (`request_firmware`/`release_firmware`), completions, mutexes, and PM8001 chip-dispatch hooks from `PM8001_CHIP_DISP`. Data comes from `pm8001_hba_info`, memory-mapped regions (`AAP1`, `IOP`, IB/OB queues), and helper dump functions such as `pm80xx_get_fatal_dump()` and `pm8001_get_gsm_dump()`.
- **Integration role:** User-triggered writes to `update_fw` parse `update <file>` or `set_nvmd <file>`, load the image into `pm8001_ha->fw_image`, then route to `pm8001_update_flash()` or `pm8001_set_nvmd()`, which in turn use chip-dispatch request builders and completion-based FW responses. Read-only attributes mirror configuration tables and live registers into sysfs for ops/debugging.
- **Risks:** Several sysfs readers have side effects (`ib_log`, `ob_log`, `iop_log`, `gsm_log` advance offsets/counters). Unsupported attributes for `chip_8001` return `0` instead of an error/empty newline. A number of paths use raw casts and `sprintf` into caller buffers. `logging_level_store`/`non_fatal_count_store` return `strlen(buf)` instead of `count`. Flash status is only loosely serialized by `fw_status`, with no broader locking beyond the in-progress flag.
- **Study notes:** Read this alongside `pm8001_hwi.c` request/response handlers: `pm8001_store_update_fw()` pairs with `pm8001_chip_{set,get}_nvmd_req()` and `pm8001_chip_fw_flash_update_req()`. The sysfs ABI is also a map of which `pm8001_hba_info` fields are considered operationally important.
