# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/lan969x/lan969x.c

Source group: `group-002592-521b2b087bae`
Grouped report: `Docs/researches/groups/group-002592-521b2b087bae_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/lan969x/lan969x.c`
Purpose: LAN969x SoC descriptor and hardware specialization table for the Sparx5 core. Important symbols: `lan969x_main_iomap[]` maps target blocks to offsets/IO ranges; `lan969x_consts` defines port counts, queue resources, VCAP metadata, and calendar dimensions; `lan969x_ops` supplies LAN969x-specific callbacks for port typing, muxing, PTP IRQ handling, DSM calendar calculation, RGMII config, and FDMA. Dependencies/integration: consumed via `lan969x_desc` match data by the shared Sparx5 core; PTP IRQ path manipulates shared `tx_skbs` queues and timestamp bookkeeping. Risks/study notes: port-number-to-device mappings are hand-coded switch statements and are critical for register instance correctness; PTP IRQ handler assumes alternating FIFO contents and silently skips non-TX entries.
