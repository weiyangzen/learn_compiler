# Research: sources/bpf-next/net/ethtool/module.c

Source group: `group-004059-949fef87abe9`
Grouped report: `Docs/researches/groups/group-004059-949fef87abe9_research.md`

## `sources/bpf-next/net/ethtool/module.c`
- Purpose: generic-netlink support for transceiver module state, mainly module power mode GET/SET and asynchronous module firmware flashing actions plus progress/error notifications.
- Important symbols: `module_prepare_data()` and `ethnl_set_module()` handle power mode policy. Firmware flashing is driven by `ethnl_act_module_fw_flash()`, `ethnl_module_fw_flash_validate()`, `module_flash_fw_schedule()`, `module_flash_fw_work_init()`, background `module_flash_fw_work()`, and notification helpers `ethnl_module_fw_flash_ntf_*()`.
- Dependencies: `module_fw.h`, firmware loader (`request_firmware_direct()`), SFP EEPROM access via `get_module_eeprom_by_page`, device reset support, devlink split-port attributes, netdev socket-private tracking, workqueues, and CMIS update helper `ethtool_cmis_fw_update()`.
- Integration role: provides the netlink-native module-management path, including long-running asynchronous firmware updates tied to a requesting netlink socket for unicast progress messages.
- Risks: flashing is heavily gated: module-specific support, device down state, no concurrent flash, no split port, reset support required. Lifetime handling is delicate: work items hold netdev refs, track per-socket closure, and manipulate `module_fw_flash_in_progress`. Any bug here can strand the busy flag or leak work/list entries.
- Study notes: the file has two distinct modes. The power-mode path is a normal ethnl request. The flash path is an action command with async worker and custom notification protocol.
