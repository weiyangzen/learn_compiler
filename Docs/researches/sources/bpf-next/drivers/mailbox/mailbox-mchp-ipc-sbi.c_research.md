# Research: sources/bpf-next/drivers/mailbox/mailbox-mchp-ipc-sbi.c

Source group: `group-002071-8d879e930544`
Grouped report: `Docs/researches/groups/group-002071-8d879e930544_research.md`

## `sources/bpf-next/drivers/mailbox/mailbox-mchp-ipc-sbi.c`
- Purpose and key symbols: Microchip IPC mailbox that fronts hardware through vendor SBI calls instead of direct MMIO. The visible protocol consists of probe/init/send/receive/status SBI payload structs, plus per-channel buffers in `struct mchp_ipc_sbi_chan`.
- Dependencies and integration: depends on RISC-V SBI (`sbi_ecall`), the mailbox framework, CPU/hart topology, and a Microchip mailbox header for channel-private structures. Probe discovers IPC capabilities over SBI, allocates mailbox channels, and wires one aggregate IRQ per cluster/hart when present.
- Risks and study notes: all message exchange relies on physically addressed kernel buffers passed to SBI via `__pa()`, so memory ownership and addressability assumptions are central. The aggregate IRQ handler’s channel-ID calculation is subtle and worth checking carefully against the hardware numbering scheme.
