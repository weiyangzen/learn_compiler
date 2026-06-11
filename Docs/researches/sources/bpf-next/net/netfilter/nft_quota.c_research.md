# Research: sources/bpf-next/net/netfilter/nft_quota.c

Source group: `group-004114-55e6d469c144`
Grouped report: `Docs/researches/groups/group-004114-55e6d469c144_research.md`

## `sources/bpf-next/net/netfilter/nft_quota.c`
- Purpose: provides the stateful nftables `quota` expression and the quota object type, tracking consumed bytes and breaking evaluation once the threshold is crossed, optionally inverted.
- Important symbols: `struct nft_quota`, `nft_overquota()`, `nft_quota_do_eval()`, object callbacks `nft_quota_obj_*`, expression callbacks `nft_quota_*`, `nft_quota_clone()`.
- Dependencies/integration: uses `atomic64_t` for quota/consumed state, netlink attrs `NFTA_QUOTA_*`, object notification via `nft_obj_notify()`, and dual registration as both `NFT_OBJECT_QUOTA` and expression `"quota"`.
- Risks: consumed bytes are incremented for every seen packet regardless of invert mode; `flags` carries both user-visible invert state and an internal depleted bit; cloning creates a fresh `consumed` allocation, so expression instances do not share counters unless using the object form.
- Study notes: object mode adds one-shot depletion notification; dump/reset intentionally caps reported consumed bytes at the quota boundary even though internal counters may exceed it.
