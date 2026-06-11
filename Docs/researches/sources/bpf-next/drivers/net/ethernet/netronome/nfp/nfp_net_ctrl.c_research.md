# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_ctrl.c

Source group: `group-002605-00f3d1f809ed`
Grouped report: `Docs/researches/groups/group-002605-00f3d1f809ed_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_ctrl.c`
- Purpose: parses TLV capability blocks from the control BAR into `struct nfp_net_tlv_caps`.
- Important symbols/config: `nfp_net_tlv_caps_reset()`, `nfp_net_tlv_caps_parse()`, and `nfp_net_tls_parse_crypto_ops()`; supported TLVs include ME frequency, mailbox region, representor capability, CCM mailbox types, crypto ops, vNIC stats, and RX stream-scan crypto ops.
- Integration/risk notes: consumed during `nfp_net_alloc()` before most higher-level initialization, so parse failures are probe blockers. The visible risks are strict length/alignment validation and precedence rules between legacy/new crypto TLVs.
