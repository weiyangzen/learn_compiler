# Research: sources/bpf-next/net/ipv6/seg6_hmac.c

Source group: `group-004082-39670a9bd71d`
Grouped report: `Docs/researches/groups/group-004082-39670a9bd71d_research.md`

## `sources/bpf-next/net/ipv6/seg6_hmac.c`
- Purpose: SRv6 HMAC key storage, lookup, compute, insertion, and skb validation.
- Important symbols/config: per-CPU `hmac_storage` ring buffer, `seg6_hmac_compute`, `seg6_hmac_validate_skb`, `seg6_hmac_info_lookup/add/del`, `seg6_push_hmac`, and per-net rhashtable init/teardown. Supported algorithms are `SEG6_HMAC_ALGO_SHA1` and `...SHA256`.
- Dependencies: crypto helpers (`hmac_sha1*`, `hmac_sha256*`), SRH/TLV layouts, per-net `seg6_pernet_data`, and device config `idev->cnf.seg6_require_hmac`.
- Integration role: provides the cryptographic backend used by SRv6 tunnel/header insertion and inbound SRH policy checks. The per-net hashtable is the state store manipulated by the genl layer in `seg6.c`.
- Risks: validation behavior depends on `seg6_require_hmac` policy (`mandatory`, `optional-if-present`, `disabled`). The HMAC text format is fixed and ABI-relevant: source address, `first_segment`, flags, key id, then all segments. The fixed ring buffer caps usable segment count (`plen >= SEG6_HMAC_RING_SIZE` returns `-EMSGSIZE`).
- Study notes: `seg6_get_tlv_hmac` assumes the HMAC TLV is the last 40 bytes of the SRH payload area. `seg6_hmac_compute` is the function to read carefully if verifying interoperability with userspace or other implementations.
