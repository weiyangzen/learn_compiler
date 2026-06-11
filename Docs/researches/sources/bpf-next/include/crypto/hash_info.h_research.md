# Research: sources/bpf-next/include/crypto/hash_info.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/crypto/hash_info.h`
Purpose: central mapping from hash algorithm IDs to names and digest sizes. Key symbols/config: digest-size macros for algorithms not defined elsewhere and extern tables `hash_algo_name[]` and `hash_digest_size[]`. Dependencies/integration: ties kernel-private hash headers together with `uapi/linux/hash_info.h` enum IDs. Risks/study notes: correctness depends on the extern arrays matching the UAPI enum ordering exactly.
