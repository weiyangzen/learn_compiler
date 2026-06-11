# Research: sources/bpf-next/drivers/net/ethernet/brocade/bna/bfa_cee.c

Source group: `group-002419-d3065d177e99`
Grouped report: `Docs/researches/groups/group-002419-d3065d177e99_research.md`

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bfa_cee.c`
- Purpose: firmware-facing CEE/LLDP/DCBX helper module for querying CEE attributes/stats and reacting to IOC failure notifications.
- Key symbols/config: formatting/endian helpers `bfa_cee_format_cee_cfg`, `bfa_cee_format_lldp_cfg`, `bfa_cee_stats_swap`; DMA sizing via `bfa_nw_cee_meminfo`; attachment and DMA setup via `bfa_nw_cee_attach` and `bfa_nw_cee_mem_claim`; command path `bfa_nw_cee_get_attr`; mailbox ISR `bfa_cee_isr`; IOC failure callback `bfa_cee_notify`.
- Dependencies/integration: depends on `bfa_cee.h`, `bfi_cna.h`, and `bfa_ioc.h`; registers a mailbox handler for `BFI_MC_CEE` and uses IOC mailbox/notify APIs, so it sits directly on top of the IOC transport layer.
- Risks/study notes: only one outstanding request per operation type is supported via `*_pending` booleans; failure handling is callback-based and opportunistic; endian normalization is selective for attributes and bulk for stats; visible public API only exposes get-attributes even though ISR paths also handle get-stats/reset-stats responses, implying other entry points may exist outside this subset.
