# Research: sources/bpf-next/include/net/flow_dissector.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/flow_dissector.h`
- Purpose: shared packet-dissection schema for extracting match/hash keys from skbs for TC, hashing, BPF flow dissectors, and classifier offload.
- Important symbols: `enum flow_dissector_key_id` enumerates all supported extracted key types; `struct flow_dissector` stores a `used_keys` bitset plus per-key offsets into a target object; `struct flow_keys` is the common compact key layout used for hashing/digests.
- Dependencies/integration: tied to userspace-visible flower flags via `TCA_FLOWER_KEY_FLAGS_*`; supports BPF via `struct bpf_flow_dissector` and `flow_dissector_bpf_prog_attach_check()` under `CONFIG_BPF_SYSCALL`.
- Risks/study notes: offsets and key presence are data-driven, so callers must check `dissector_uses_key()` before casting targets; MPLS/tunnel options have fixed-size caps, which bound feature support and memory layout.
