# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_init.c

Source group: `group-002627-42ee7d181b32`
Grouped report: `Docs/researches/groups/group-002627-42ee7d181b32_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_init.c`

Purpose: firmware/bootstrap support for 82xx: CRB address translation, ROM reads, POST/pinit, firmware image validation/loading, flash layout parsing, heartbeat/reset decisions, and firmware resource acquisition/release.

Important symbols/configuration:
- `crb_addr_xform[]`, `crb_addr_transform_setup()`, `qlcnic_decode_crb_addr()`: convert internal Phantom CRB addresses from ROM init tables into PCI-visible offsets.
- ROM access: `qlcnic_wait_rom_done()`, `do_rom_fast_read()`, `qlcnic_rom_fast_read()`, `qlcnic_rom_fast_read_words()`.
- POST/init path: `qlcnic_pinit_from_rom()` halts PEG/NIU/timers, parses CRB init tuples from ROM, writes filtered init values, then releases protocol engines.
- Firmware readiness checks: `qlcnic_cmd_peg_ready()`, `qlcnic_receive_peg_ready()`, `qlcnic_check_fw_status()`.
- IDC/bootstrap timing: `qlcnic_setup_idc_param()` reads per-device init/reset timeouts from ROM.
- Flash layout helpers: `qlcnic_get_flt_entry()`, `qlcnic_check_flash_fw_ver()`.
- Unified image parsing/validation: `qlcnic_get_table_desc()`, `qlcnic_validate_*()`, `qlcnic_get_data_desc()`, `qlcnic_get_fw_offs()`, `qlcnic_get_fw_version()`, `qlcnic_get_bios_version()`.
- Firmware reset heuristics: `qlcnic_check_fw_hearbeat()`, `qlcnic_need_fw_reset()`, `qlcnic_rom_lock_recovery()`.
- Load path: `qlcnic_request_firmware()`, `qlcnic_validate_firmware()`, `qlcnic_load_firmware()`, `qlcnic_release_firmware()`.

Dependencies:
- Uses ROM lock helpers and PCI semaphore helpers defined elsewhere.
- Calls into `qlcnic_pci_mem_write_2M()` from `qlcnic_hw.c` for loading bootloader/firmware into device memory.
- Depends on firmware blob layout structs (`uni_table_desc`, `uni_data_desc`, `qlcnic_flt_header`, `qlcnic_flt_entry`) and many ROM offset macros from `qlcnic.h`.

Integration role:
- Core of 82xx firmware bring-up invoked by `qlcnic_82xx_start_firmware()` in `qlcnic_main.c`.
- Supplies both “load from host file” and “load from flash” fallback behavior.

Risks:
- Unified ROM parsing trusts many offset/size fields after only minimal bounds checks; malformed images can still produce subtle bad offsets.
- `qlcnic_pinit_from_rom()` performs many raw register writes with skip lists; board-specific mistakes here are catastrophic.
- Firmware version/BIOS compatibility checks gate boot; mismatch handling is strict and may force maintenance mode.
- Heartbeat logic is simplistic: it detects a stuck counter, not deeper partial-failure modes.

Study notes:
- Follow the 82xx boot sequence in order: `qlcnic_can_start_firmware()` in `main` -> `qlcnic_request_firmware()/check_flash_fw_ver()` -> `qlcnic_pinit_from_rom()` -> `qlcnic_load_firmware()` -> `qlcnic_check_fw_status()`.
- The unified ROM validation helpers are the best place to understand the on-disk firmware container format visible to this driver.
