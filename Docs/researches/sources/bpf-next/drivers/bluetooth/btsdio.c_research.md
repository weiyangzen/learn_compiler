# Research: sources/bpf-next/drivers/bluetooth/btsdio.c

Source group: `group-001074-5708da9d71c6`
Grouped report: `Docs/researches/groups/group-001074-5708da9d71c6_research.md`

## `sources/bpf-next/drivers/bluetooth/btsdio.c`
- Purpose: Generic SDIO Bluetooth HCI transport driver for SDIO class A/B devices.
- Important symbols/config:
  - `btsdio_table[]`: matches generic SDIO Bluetooth classes.
  - `struct btsdio_data`: minimal transport state with `hdev`, `sdio_func`, TX workqueue item, and TX skb queue.
  - Register definitions like `REG_RDAT`, `REG_TDAT`, `REG_PC_RRT`, `REG_INTRD`, `REG_MD_SET` model the SDIO device register protocol.
  - RX/TX paths:
    - `btsdio_tx_packet()` prepends a 4-byte Type-A length/type header and writes via `sdio_writesb()`.
    - `btsdio_rx_packet()` reads the same framing, validates type, then forwards to `hci_recv_frame()`.
- Dependencies/integration:
  - Uses SDIO core host claiming/IRQ APIs and standard HCI device registration.
  - `btsdio_probe()` allocates an `hci_dev`, wires `open/close/flush/send`, and registers it with the Bluetooth core.
- Risks:
  - RX length validation is minimal but critical: malformed `hdr[0..2]` can reject packets with `-EILSEQ`.
  - TX retry behavior is simple: failed send requeues head skb in worker and increments `err_tx`.
  - Broadcom non-removable SDIO devices are explicitly ignored because they use UART for Bluetooth; missing that quirk would bind the wrong transport.
- Study notes:
  - This is a straightforward transport-only driver with no firmware loading path in the visible code.
  - Core lifecycle is `probe -> hci_register_dev -> open/IRQ -> rx/tx worker -> remove`.
