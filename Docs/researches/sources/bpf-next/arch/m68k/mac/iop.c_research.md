# Research: sources/bpf-next/arch/m68k/mac/iop.c

Source group: `group-000763-70319ecea3ef`
Grouped report: `Docs/researches/groups/group-000763-70319ecea3ef_research.md`

## `sources/bpf-next/arch/m68k/mac/iop.c`
Implements management for Macintosh IOP coprocessors (SCC and ISM): detection, shared-RAM access helpers, message pool/queueing, listener registration, code upload/download/compare, and the ISM interrupt handler. Key structures are `iop_base[]`, `iop_msg_pool`, per-channel `iop_send_queue`, and `iop_listeners`; important entry points are `iop_init`, `iop_register_interrupts`, `iop_send_message`, and `iop_complete_message`. Integration role is firmware-style mailbox IPC for ADB/SCC/floppy subsystems; visible risk is weak error handling, especially `iop_handle_recv()` not checking for `iop_get_unused_msg()` failure before dereferencing.
