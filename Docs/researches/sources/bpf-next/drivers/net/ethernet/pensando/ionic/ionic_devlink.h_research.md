# Research: sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_devlink.h

Source group: `group-002610-726a2bb4d93c`
Grouped report: `Docs/researches/groups/group-002610-726a2bb4d93c_research.md`

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_devlink.h`
Purpose: declaration header for devlink helpers and firmware update entry point.

Important symbols/configuration: prototypes for `ionic_firmware_update()` and devlink allocation/registration helpers.

Dependencies: `struct ionic_lif`, `struct firmware`, `struct netlink_ext_ack`, and `struct ionic`.

Integration role: shared boundary between `ionic_bus_pci.c`, `ionic_devlink.c`, and `ionic_fw.c`.

Risks: none visible.

Study notes: `ionic_firmware_update()` is intentionally exposed at the header level because devlink flash ops are separate from the firmware implementation file.
