# Research: sources/bpf-next/include/linux/key-type.h

Source group: `group-003768-b425379879ac`
Grouped report: `Docs/researches/groups/group-003768-b425379879ac_research.md`

## `sources/bpf-next/include/linux/key-type.h`
- Purpose: defines the kernel key-type interface used by the key retention service for add/update/match/read/request-key behavior.
- Important symbols:
  - payload parsing/matching: `struct key_preparsed_payload`, `struct key_match_data`.
  - type contract: `struct key_type` with hooks like `preparse`, `instantiate`, `update`, `match_preparse`, `revoke`, `destroy`, `describe`, `read`, asymmetric crypto ops.
  - registration/helpers: `register_key_type()`, `unregister_key_type()`, `key_payload_reserve()`, `key_instantiate_and_link()`, `key_reject_and_link()`, `generic_key_instantiate()`.
- Dependencies: `struct key`, key payload/keyring infrastructure, seq_file, errno, optional asymmetric-key parameter structs.
- Integration role: pluggable backend interface for each key class (keyring, asymmetric keys, etc.) used by kernel and userspace key operations.
- Risks:
  - preparsed payload lifecycle is hook-driven; types providing `preparse()` must correctly pair it with `free_preparse()`.
  - quota accounting is the type’s responsibility via `def_datalen` or `key_payload_reserve()`.
- Study notes: match preprocessing is separate from payload preprocessing, which matters when analyzing lookup performance or custom search semantics.
