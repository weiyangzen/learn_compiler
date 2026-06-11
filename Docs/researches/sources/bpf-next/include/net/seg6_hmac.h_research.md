# Research: sources/bpf-next/include/net/seg6_hmac.h

Source group: `group-003839-8d41b4e9994c`
Grouped report: `Docs/researches/groups/group-003839-8d41b4e9994c_research.md`

## `sources/bpf-next/include/net/seg6_hmac.h`
- Purpose: SRv6 HMAC support definitions and API.
- Important symbols: `SEG6_HMAC_RING_SIZE`, `struct seg6_hmac_info` with raw and prepared key material, lookup/add/del APIs, `seg6_hmac_compute()`, `seg6_push_hmac()`, `seg6_hmac_validate_skb()`, and per-net init/exit hooks.
- Dependencies/integration: couples crypto SHA1/SHA256 support with SRH processing, per-net hash tables, and routing/socket headers.
- Risks: key material is retained both raw (`secret`) and prepared (`key` union), so secrecy/lifetime discipline matters. Algorithm choice is runtime via `alg_id`.
- Study notes: this header separates storage/indexing concerns (`seg6_hmac_info`) from packet-path helpers. Config stubs show the whole feature can compile out cleanly.
