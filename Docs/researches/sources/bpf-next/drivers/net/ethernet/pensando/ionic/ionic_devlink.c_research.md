# Research: sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_devlink.c

Source group: `group-002610-726a2bb4d93c`
Grouped report: `Docs/researches/groups/group-002610-726a2bb4d93c_research.md`

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_devlink.c`
Purpose: devlink integration for firmware flashing and device identity reporting.

Important symbols/configuration: `ionic_dl_flash_update()` forwards devlink flash requests to `ionic_firmware_update()`. `ionic_dl_info_get()` publishes running FW version plus ASIC ID/rev and serial number from `idev.dev_info`. `ionic_devlink_alloc()/free()/register()/unregister()` wrap devlink object lifecycle and create a physical port.

Dependencies: devlink core, `ionic_devlink.h`, `ionic_lif.h`, and firmware-update helper from `ionic_fw.c`.

Integration role: exposes management-plane capabilities beyond netdev/ioctl space and binds the netdevice to a devlink port via `SET_NETDEV_DEVLINK_PORT()`.

Risks: `ionic_devlink_register()` calls `devlink_port_register()` before `devlink_register()`; that is a normal pattern but means partial registration unwind matters. Info strings depend on `ionic_init_devinfo()` having populated `dev_info` earlier.

Study notes: all devlink state lives inside the devlink-private `struct ionic`, so probe begins with `ionic_devlink_alloc()` rather than a plain `kzalloc`.
