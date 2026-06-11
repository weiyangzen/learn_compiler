# Research: sources/bpf-next/net/xfrm/xfrm_algo.c

Source group: `group-004159-efb8953afefa`
Grouped report: `Docs/researches/groups/group-004159-efb8953afefa_research.md`

## `sources/bpf-next/net/xfrm/xfrm_algo.c`
- Purpose: central registry of IPsec-supported AEAD/auth/encryption/compression algorithms and lookup/probing helpers.
- Important symbols: static descriptor tables `aead_list`, `aalg_list`, `ealg_list`, `calg_list`; generic matcher `xfrm_find_algo`; exported lookup APIs `xfrm_*_get_byid`, `xfrm_*_get_byname`, `xfrm_aead_get_byname`, index accessors, `xfrm_probe_algs`, and PF_KEY support counters.
- Dependencies: uses Linux crypto capability probes (`crypto_has_aead`, `crypto_has_ahash`, `crypto_has_skcipher`, `crypto_has_acomp`) and PF_KEY SADB algorithm IDs.
- Integration role: validates algorithm names/IDs used by state setup and user APIs, and caches runtime availability in each descriptor’s `available` field.
- Risks: descriptor availability is mutable shared state with no explicit locking here; correctness depends on crypto layer probe semantics and on table metadata matching actual IPsec requirements.
- Study notes: the tables encode not just names but IV length, key-size bounds, truncation bits, and PF_KEY exposure, so this file is the ABI/negotiation reference point for supported transforms.
