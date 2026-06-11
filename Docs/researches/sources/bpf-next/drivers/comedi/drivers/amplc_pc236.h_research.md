# Research: sources/bpf-next/drivers/comedi/drivers/amplc_pc236.h

Source group: `group-001201-831725a0fe62`
Grouped report: `Docs/researches/groups/group-001201-831725a0fe62_research.md`

## `sources/bpf-next/drivers/comedi/drivers/amplc_pc236.h`
- Shared header for ISA/PCI PC236-family support. The key API is `struct pc236_board`, which supplies optional callback hooks `intr_update_cb` and `intr_chk_clr_cb` for board-specific interrupt enable/ack handling, plus `struct pc236_private` for PLX local-config base and software IRQ-enable state.
- Integration role is an internal contract between common logic and board-specific front-ends. Risk/study note: callbacks are optional, so common code must handle boards with and without explicit interrupt-clear hardware.
