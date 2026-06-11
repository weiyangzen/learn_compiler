# Research: sources/bpf-next/include/crypto/cast6.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/crypto/cast6.h`
Purpose: CAST6 cipher context and entry points. Key symbols/config: size macros, `cast6_ctx`, internal `__cast6_setkey()`, wrapper `cast6_setkey()`, and low-level encrypt/decrypt functions. Dependencies/integration: also uses shared CAST constants from `cast_common.h`. Risks/study notes: both raw-context and `crypto_tfm`-based setkey APIs are exposed, which is useful for library reuse but easy to misuse inconsistently.
