# Research: sources/bpf-next/include/crypto/cast5.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/crypto/cast5.h`
Purpose: CAST5 cipher context and core entry points. Key symbols/config: size macros, `cast5_ctx` with mask/rotation subkeys and `rr` round-count flag, `cast5_setkey()`, and low-level `__cast5_encrypt()` / `__cast5_decrypt()`. Dependencies/integration: depends on generic crypto types and shared CAST S-box tables via `cast_common.h`. Risks/study notes: `rr` encodes the RFC 2144 12-vs-16-round distinction from key size, so key setup is security-critical.
