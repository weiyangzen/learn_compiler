# Research: sources/bpf-next/include/crypto/blake2s.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/crypto/blake2s.h`
Purpose: BLAKE2s analogue of `blake2b.h` for 32-bit word state and smaller output/key sizes. Key symbols/config: size enums, `blake2s_ctx`, IV constants, shared-style init/update/final APIs, and one-shot `blake2s()`. Dependencies/integration: same API shape as BLAKE2b, enabling interchangeable higher-level use. Risks/study notes: same keyed-buffer preload behavior and same debug-only misuse checks; callers must choose appropriate output length up to 32 bytes.
