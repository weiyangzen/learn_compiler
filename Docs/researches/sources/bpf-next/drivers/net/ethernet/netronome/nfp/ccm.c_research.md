# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/ccm.c

Source group: `group-002602-fbda7b1666dd`
Grouped report: `Docs/researches/groups/group-002602-fbda7b1666dd_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/ccm.c`
- Purpose: common control-message manager for request/reply firmware communication, including tag allocation, reply matching, timeout handling, and RX queueing.
- Important symbols/flow:
  - Tag management: `nfp_ccm_alloc_tag()`, `nfp_ccm_free_tag()`, with a reuse window capped by `NFP_CCM_TAG_ALLOC_SPAN`.
  - Reply lookup/wait path: `__nfp_ccm_reply()`, `nfp_ccm_reply()`, `nfp_ccm_reply_drop_tag()`, `nfp_ccm_wait_reply()`.
  - End-to-end RPC: `nfp_ccm_communicate()` stamps the CCM header, transmits via `__nfp_app_ctrl_tx()`, waits for a reply, and validates reply type/size.
  - RX path: `nfp_ccm_rx()` validates header length, checks whether a tag is outstanding, queues replies, and wakes waiters.
- Dependencies: `struct nfp_app`, control-channel lock helpers, skb queues, wait queues, CCM header helpers from `ccm.h`.
- Integration role: transport substrate used by BPF control messaging (`bpf/cmsg.c`) and potentially other firmware features sharing the CCM protocol.
- Risks:
  - Reply matching is linear over `ccm->replies`; acceptable for low traffic, but not optimized for heavy parallelism.
  - Timeouts free tags carefully to avoid premature reuse, but late replies can still arrive and get dropped as unsolicited.
  - `nfp_ccm_clean()` only warns on leftover replies; callers must ensure shutdown drains the queue.
- Study notes: this is a thin synchronous RPC layer built on top of an asynchronous control channel.
