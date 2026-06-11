# Research: sources/bpf-next/drivers/bluetooth/btmtkuart.c

Source group: `group-001073-da25850831eb`
Grouped report: `Docs/researches/groups/group-001073-da25850831eb_research.md`

## `sources/bpf-next/drivers/bluetooth/btmtkuart.c`
- Purpose: MediaTek Bluetooth serial/serdev transport driver for both built-in SoC and standalone UART-attached devices.
- Important symbols/configuration: `BTMTKUART_*` TX/wait/wakeup bits; `BTMTKUART_FLAG_STANDALONE_HW`; STP framing via `struct mtk_stp_hdr`; DT-derived runtime/boot pinctrl, GPIO, regulator, and baud-rate settings.
- Data path: TX wraps HCI frames with an STP header/trailer in `btmtkuart_send_frame()` and sends from a workqueue; RX uses `mtk_stp_split()` to peel STP framing and then feeds H4 reassembly via `h4_recv_buf()`.
- Control/setup: `mtk_hci_wmt_sync()` mirrors the SDIO WMT event-wait model; `btmtkuart_change_baudrate()` coordinates host/device UART speed switching through `BTMTK_WMT_HIF`; `btmtkuart_setup()` optionally wakes MCUSYS, downloads firmware, enables the function, and programs low-power settings.
- Integration role: registers an `hci_dev` on the `serdev` bus, sets `set_bdaddr` to the shared MediaTek helper, and uses DT match data to choose standalone vs built-in hardware behavior.
- Dependencies: serdev, regulator, clocks, GPIO, pinctrl, runtime PM, firmware loader, HCI core, and shared MediaTek helpers from `btmtk.h`.
- Risks: STP framing state (`stp_cursor`, `stp_dlen`) is stateful across chunks and resyncs heuristically; `btmtkuart_setup()` calls `btmtkuart_change_baudrate(hdev)` without checking its return value; standalone boot sequencing depends on board wiring and DT correctness for `boot`, `reset`, and pinctrl states.
- Study notes: distinguish two hardware models early. Built-in SoC relies on runtime PM/clock gating, while standalone hardware does explicit power, boot-strap, reset, and baud-rate transitions.
