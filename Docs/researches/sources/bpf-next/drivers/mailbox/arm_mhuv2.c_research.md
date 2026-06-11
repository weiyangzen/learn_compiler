# Research: sources/bpf-next/drivers/mailbox/arm_mhuv2.c

Source group: `group-002070-10deedb36752`
Grouped report: `Docs/researches/groups/group-002070-10deedb36752_research.md`

## `sources/bpf-next/drivers/mailbox/arm_mhuv2.c`
- Purpose: full ARM MHUv2 driver supporting separate sender/receiver frames and mixed transport protocols (doorbell and data-transfer) configured from DT.
- Key symbols: packed register structs for sender/receiver frames, `enum mhuv2_transport_protocol`, `struct mhuv2_mbox_chan_priv`, protocol op tables `mhuv2_doorbell_ops` / `mhuv2_data_transfer_ops`, `mhuv2_parse_channels()`, `mhuv2_mbox_of_xlate()`.
- Dependencies/integration: AMBA, OF, mailbox framework, and `linux/mailbox/arm_mhuv2_message.h`. Sender/receiver are separate compatibles (`"arm,mhuv2-tx"` / `"arm,mhuv2-rx"`), and `arm,mhuv2-protocols` drives logical channel layout.
- Risks: several paths busy-wait (`while (!access_ready)`, repeated `last_tx_done()` polling in data transfer). Data-transfer mode forbids a zero first word in each round because receiver interrupt generation depends on the last window write. Channel/window math is dense and protocol-table driven, so DT mistakes can produce subtle misrouting rather than simple probe failure.
