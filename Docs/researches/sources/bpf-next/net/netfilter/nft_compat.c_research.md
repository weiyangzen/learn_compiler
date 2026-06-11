# Research: sources/bpf-next/net/netfilter/nft_compat.c

Source group: `group-004113-b7144d81df8a`
Grouped report: `Docs/researches/groups/group-004113-b7144d81df8a_research.md`

## `sources/bpf-next/net/netfilter/nft_compat.c`
Purpose: bridge `x_tables` matches/targets into nftables expressions `"match"` and `"target"`, plus expose a nfnetlink compatibility query path (`nfnl_compat_subsys`). Important symbols are the `nft_match_type`/`nft_target_type` selectors, `nft_parse_compat()`, family-specific eval paths (`nft_target_eval_xt`, `_bridge`), large-match handling via `NFT_MATCH_LARGE_THRESH`, and lifecycle helpers that call xtables check/destroy hooks and manage module refs. Dependencies/integration: heavy coupling to xtables APIs (`xt_request_find_*`, `xt_check_*`, hook masks, table dependencies like `"nat"`), nftables transaction teardown (`nf_tables_trans_destroy_flush_work`), and netlink attribute policies. Risks/study notes: user blob sizes and padding are security-sensitive, hook/table/family validation is fragmented across init/validate, and module/request_module fallback behavior for `LOG`/`NFLOG` is worth tracing with xtables extension loading.
