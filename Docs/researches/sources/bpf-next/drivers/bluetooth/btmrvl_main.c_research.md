# Research: sources/bpf-next/drivers/bluetooth/btmrvl_main.c

Source group: `group-001072-834cdd0698b2`
Grouped report: `Docs/researches/groups/group-001072-834cdd0698b2_research.md`

## `sources/bpf-next/drivers/bluetooth/btmrvl_main.c`
Purpose: common Marvell Bluetooth driver logic above the transport layer. It manages the service thread, vendor command/event protocol, HCI device registration, power-save/host-sleep flows, device-tree calibration/config, and TX framing.

Important symbols/configuration:
- Event/interrupt processing:
  - `btmrvl_interrupt()` marks wake state and wakes the main thread.
  - `btmrvl_check_evtpkt()` intercepts `HCI_EV_CMD_COMPLETE` to satisfy synchronous vendor command waits and optionally suppress Marvell vendor responses.
  - `btmrvl_process_event()` consumes Marvell vendor events and updates PS/HS/module state.
- Synchronous command path is `btmrvl_send_sync_cmd()`, using the shared TX queue plus `cmd_wait_q`.
- Setup/config path is `btmrvl_setup()`: module bring-up, DT-based GPIO/gap/calibration load, SCO-to-host routing, pscan reporting, PS enable, and HS config.
- Main service loop `btmrvl_service_main_thread()` arbitrates interrupts, wakeups from PS sleep, and queued TX packets.
- HCI integration is installed in `btmrvl_register_hdev()` with custom `send`, `setup`, `set_bdaddr`, and `wakeup`.

Dependencies:
- Bluetooth HCI core, kernel thread/waitqueue APIs, DT property readers, and SDIO card definitions from `btmrvl_sdio.h`.
- Transport callbacks supplied through `btmrvl_private`.

Integration role:
- Serves as the reusable Marvell core for SDIO-based transport code.
- TX packets are repackaged with a 4-byte Marvell transport header in `btmrvl_tx_pkt()` before calling the transport `hw_host_to_card()` callback.

Risks:
- `btmrvl_enable_ps()` logs errors but always returns `0`, which can hide setup failures.
- The main thread and synchronous command path share the same TX queue and flags; races are controlled informally through state flags and waits.
- Event filtering in `btmrvl_check_evtpkt()` drops vendor command-complete packets after wakeup, so protocol assumptions are tight.
- DT calibration loading assumes a fixed `BT_CAL_DATA_SIZE` payload.

Study notes:
- The architectural center is the service thread, not IRQ context.
- Marvell vendor commands are sent as HCI packets with `MRVL_VENDOR_PKT` type, then wrapped again by the Marvell transport header before reaching hardware.
- PS/HS behavior is split across interrupt updates, vendor event handling, and queued command issuance; follow those three together.
