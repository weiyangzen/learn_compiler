# Research: sources/bpf-next/net/netfilter/nft_queue.c

Source group: `group-004114-55e6d469c144`
Grouped report: `Docs/researches/groups/group-004114-55e6d469c144_research.md`

## `sources/bpf-next/net/netfilter/nft_queue.c`
- Purpose: implements the nftables `queue` verdict expression, either to a fixed NFQUEUE number/range or to a queue number loaded from a register.
- Important symbols: `struct nft_queue`, `nft_queue_eval()`, `nft_queue_sreg_eval()`, `nft_queue_validate()`, `nft_queue_select_ops()`, `nft_queue_type`; flags include bypass and CPU fanout handling.
- Dependencies/integration: depends on nf_tables verdict registers, NFQUEUE encoding macros, `nfqueue_hash()`, `raw_smp_processor_id()`, and hook/family validation. `select_ops` chooses fixed-number or register-based form.
- Risks: register-based mode explicitly rejects `NFT_QUEUE_FLAG_CPU_FANOUT`; supported families exclude `NFPROTO_NETDEV` because `okfn` is missing; queue range overflow is guarded, but misconfiguration still resolves to immediate rule failure at init time.
- Study notes: fixed mode supports hash or CPU fanout across a queue range; register mode is much simpler and only wraps the loaded queue into `NF_QUEUE_NR()`.
