# Research: sources/bpf-next/drivers/bluetooth/btnxpuart.c

Source group: `group-001073-da25850831eb`
Grouped report: `Docs/researches/groups/group-001073-da25850831eb_research.md`

## `sources/bpf-next/drivers/bluetooth/btnxpuart.c`
- Purpose: NXP Bluetooth UART/serdev driver with bootloader-driven firmware download, power-save control, independent reset handling, and firmware dump support.
- Important symbols/configuration: many firmware-name constants keyed by chip ID and secure/open loader state; TX state bits track firmware download, boot-signature check, reset, and dump progress; `ps_data` encapsulates host/device wake wiring and timers; V1/V3 bootloader packet structs define the download protocol.
- Firmware/control path: `nxp_setup()` first checks boot signature, then either assumes firmware is already running or performs download via `nxp_download_firmware()`. V1 and V3 bootloaders are handled separately by `nxp_recv_fw_req_v1()` and `nxp_recv_fw_req_v3()`, including timeout/baud-rate bootloader commands and CRC/offset recovery.
- Power-save logic: `ps_setup()`, `ps_init()`, `send_ps_cmd()`, `send_wakeup_method_cmd()`, and timer/workqueue helpers manage controller sleep/awake state using BREAK, DTR, RTS, or GPIO methods plus optional host-wakeup IRQ.
- Runtime integration: registers an `hci_dev` over serdev; intercepts user-issued vendor commands in `nxp_enqueue()` to keep driver state coherent; supports coredump via `hci_devcd_register()` and ACL-framed firmware dump chunks.
- Dependencies: serdev, firmware loader, CRC8/CRC32, GPIO/IRQ/reset/regulator subsystems, HCI core, and `h4_recv_buf()` packet parsing.
- Risks: the driver is highly stateful and multiplexes normal HCI, bootloader traffic, reset recovery, and coredump traffic on one UART; several flows depend on side effects from receive handlers waking wait queues; firmware-name override from DT only applies to non-helper downloads; power-save command interception means userspace-visible vendor commands may be consumed and resent by the driver instead of going straight through.
- Study notes: understand the receive handlers first; unlike simpler HCI UART drivers, a large part of the protocol is driven by asynchronous bootloader request packets rather than just command/response exchanges.
