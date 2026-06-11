# Research: sources/bpf-next/drivers/usb/misc/usb-ljca.c

Source group: `group-003444-eb5d045544b5`
Grouped report: `Docs/researches/groups/group-003444-eb5d045544b5_research.md`

## `sources/bpf-next/drivers/usb/misc/usb-ljca.c`
- Purpose: USB transport and enumeration driver for Intel La Jolla Cove Adapter, creating auxiliary devices for GPIO/I2C/SPI clients discovered from firmware.
- Important symbols: `struct ljca_adapter` holds USB pipes, RX URB, TX/RX buffers, synchronization (`spinlock`, `mutex`, `completion`), client list, and disconnect state. Public client-facing helpers are `ljca_transfer()`, `ljca_transfer_noack()`, `ljca_register_event_cb()`, and `ljca_unregister_event_cb()`.
- Protocol model: firmware messages use packed `struct ljca_msg { type, cmd, flags, len, data[] }` with `LJCA_ACK_FLAG`, `LJCA_RESP_FLAG`, `LJCA_CMPL_FLAG`. `ljca_send()` serializes command submission, copies payload into `tx_buf`, optionally waits for ack via `cmd_completion`, and `ljca_recv()` continuously resubmits the RX URB.
- Enumeration flow: `ljca_enumerate_clients()` performs `ljca_reset_handshake()`, then queries GPIO/I2C/SPI descriptors using management commands and turns each descriptor into an auxiliary device via `ljca_new_client_device()`.
- ACPI integration: `ljca_auxdev_acpi_bind()` maps auxiliary children to ACPI companions using `_HID`/UID heuristics rather than `_ADR`, with special handling for BIOS quirks and split-parent searches.
- Dependencies/integration: depends on `linux/usb/ljca.h` for client-facing structs/constants, auxiliary bus, ACPI companion assignment, bitmap helpers, and runtime PM (`usb_autopm_get_interface`, autosuspend enablement).
- Risks: command matching only checks `type` and `cmd`, so same-type concurrent operations are prevented by the adapter mutex rather than protocol IDs; RX path blindly resubmits URBs after most errors; enumeration failure tears down all clients immediately by marking `disconnect`.
- Study notes: this file is primarily a message broker plus device enumerator. Focus on `ljca_send()`/`ljca_recv()` first, then the descriptor parsers and auxiliary device creation path.
