# Research: sources/bpf-next/include/crypto/blake2b.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/crypto/blake2b.h`
Purpose: BLAKE2b hashing context definition plus init/one-shot convenience API. Key symbols/config: size enums, `blake2b_ctx`, IV constants, internal `__blake2b_init()`, public `blake2b_init`, `blake2b_init_key`, `blake2b_update`, `blake2b_final`, and one-shot `blake2b()`. Dependencies/integration: depends on basic types/string ops and uses `WARN_ON()` in debug builds for API misuse. Risks/study notes: keyed mode preloads the first full block buffer per BLAKE2 design; `outlen` and `keylen` validation is debug-only in the inline wrappers, not a hard runtime error path here.
