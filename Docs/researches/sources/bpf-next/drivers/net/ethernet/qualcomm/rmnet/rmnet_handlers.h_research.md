# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/rmnet/rmnet_handlers.h

Source group: `group-002630-b89e7fa66ad1`
Grouped report: `Docs/researches/groups/group-002630-b89e7fa66ad1_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/rmnet/rmnet_handlers.h`
- Purpose: public handler interface for the RMNET datapath.
- Important symbols: `rmnet_egress_handler(struct sk_buff *skb)` and `rmnet_rx_handler(struct sk_buff **pskb)`.
- Dependencies/integration: includes `rmnet_config.h` for `rx_handler_result_t` and shared RMNET types/flags; consumed by the VND driver and likely registration code elsewhere.
- Risks/study notes: header is intentionally thin; behavior is defined entirely in `rmnet_handlers.c`, so call sites must understand ownership semantics (`RX_HANDLER_CONSUMED`, skb freed on many error paths).
