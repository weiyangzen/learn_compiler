# Research: sources/bpf-next/net/netfilter/nft_ct_fast.c

Source group: `group-004113-b7144d81df8a`
Grouped report: `Docs/researches/groups/group-004113-b7144d81df8a_research.md`

## `sources/bpf-next/net/netfilter/nft_ct_fast.c`
Purpose: a reduced fast-eval implementation for a small subset of `ct` read keys when retpoline mitigation is enabled. Important symbols are `nft_ct_get_fast_eval()` and its limited key coverage (`STATE`, `DIRECTION`, `STATUS`, optionally `MARK`/`SECMARK`). Dependencies/integration: exported for use by `nft_ct.c` fast ops selection, and only compiled when `CONFIG_NFT_CT` is enabled. Risks/study notes: unsupported keys trigger `WARN_ON_ONCE` and `NFT_BREAK`, so parity with the full evaluator must be preserved deliberately.
