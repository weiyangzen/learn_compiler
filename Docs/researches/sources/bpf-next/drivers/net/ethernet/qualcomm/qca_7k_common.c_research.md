# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/qca_7k_common.c

Source group: `group-002629-253c4859593a`
Grouped report: `Docs/researches/groups/group-002629-253c4859593a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/qca_7k_common.c`
Purpose: framing helpers for the QCA serial transports, including header/footer creation and a bytewise receive state machine. Important symbols are `qcafrm_create_header()`, `qcafrm_create_footer()`, and `qcafrm_fsm_decode()`. Dependencies are the state enum and constants from `qca_7k_common.h`; integration role is shared between SPI and UART drivers. Risks/study notes: the decoder overloads `handle->offset` to store either payload length or write offset, so state transitions matter; header/footer bytes are hard-coded and there is no checksum.
