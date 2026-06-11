# Research: sources/bpf-next/include/keys/asymmetric-type.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/keys/asymmetric-type.h`
Core asymmetric-key type definitions. It declares `key_type_asymmetric`, fixes payload-slot meanings through `enum asymmetric_payload_bits`, defines binary key-ID containers (`asymmetric_key_id`, `asymmetric_key_ids`), exposes lookup/comparison/generation helpers, and provides inline accessors for key IDs and public keys. Risks: these payload-slot indices are effectively ABI within the key subsystem, and `struct asymmetric_key_id` uses flexible array sizing with `__counted_by(len)`.
