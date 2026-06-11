# Research: sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_fw.c

Source group: `group-002610-726a2bb4d93c`
Grouped report: `Docs/researches/groups/group-002610-726a2bb4d93c_research.md`

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_fw.c`
Purpose: devlink-driven firmware download/install/activate flow over device commands.

Important symbols/configuration: long timeouts (`IONIC_FW_INSTALL_TIMEOUT` = 25 minutes, `IONIC_FW_SELECT_TIMEOUT` = 30s) reflect worst-case CPLD update behavior. `ionic_dev_cmd_firmware_download()/install()/activate()` build firmware control commands. `ionic_firmware_update()` chunks the image through `idev->dev_cmd_regs->data`, reports progress via `devlink_flash_update_*_notify()`, waits for install/activate status with `ionic_fw_status_long_wait()`, and uses the completion’s returned `fw_slot` for activation.

Dependencies: firmware loader, devlink, netdev logging, MMIO memcpy helpers, and generic devcmd wait/comp helpers.

Integration role: backend for `devlink flash update`, turning a firmware blob into a staged download plus asynchronous install/select sequence.

Risks: the staging buffer is limited to `sizeof(dev_cmd_regs->data)`, so correctness depends on chunking and firmware offset handling. Long waits poll with repeated devcmds and `msleep(20)`, which is simple but blocks the management path for a long time. Errors propagate to extack strings, but partial install state after failure is device/firmware dependent and not addressed here.

Study notes: this path assumes `dev_cmd_regs` is MMIO-accessible throughout the update. The progress notifier interval is `fw->size / 32`, so very small images may generate sparse status updates.
