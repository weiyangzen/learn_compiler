# Research: sources/bpf-next/net/netfilter/nft_ct.c

Source group: `group-004113-b7144d81df8a`
Grouped report: `Docs/researches/groups/group-004113-b7144d81df8a_research.md`

## `sources/bpf-next/net/netfilter/nft_ct.c`
Purpose: the main conntrack nftables module, covering `ct` get/set expressions, `notrack`, and CT-related objects for helper assignment, expectations, and timeout policies. Key symbols are `nft_ct_get_eval()`/`nft_ct_set_eval()`, `nft_ct_select_ops()` choosing get/set/zone/fast paths, per-CPU CT templates under `CONFIG_NF_CONNTRACK_ZONES`, and object types `NFT_OBJECT_CT_HELPER`, `CT_EXPECT`, and optionally `CT_TIMEOUT`. Dependencies/integration: tightly coupled to conntrack core, labels, ecache, helper, timeout, expectation, seqadj, and chain validation; init/destroy paths balance `nf_ct_netns_get/put` and feature-specific refcounts. Risks/study notes: many behaviors are `#ifdef`-gated, zone setting depends on template reuse and queue/drop interaction, and get/set key validation is the main semantic contract to study before touching register sizes or family handling.
