# Research: sources/bpf-next/crypto/tcrypt.h

Source group: `group-000974-2dea4a2b47c4`
Grouped report: `Docs/researches/groups/group-000974-2dea4a2b47c4_research.md`

## `sources/bpf-next/crypto/tcrypt.h`
- Purpose: local data header for `tcrypt.c`, defining benchmark templates and static test vectors.
- Important symbols/config: template structs `cipher_speed_template`, `aead_speed_template`, `hash_speed`; DES3 vector `des3_speed_template`; null-terminated key-size arrays such as `speed_template_16_24_32` and `aead_speed_template_20_28_36`; `generic_hash_speed_template` enumerates `(blen, plen)` combinations.
- Dependencies/integration: consumed directly by `tcrypt.c` to drive mode-specific benchmark loops; the zero terminators are part of the control protocol for iterating key-size arrays.
- Risks/study notes: definitions are `static` in a header, so each translation unit would get its own copy if included elsewhere; the file is effectively configuration data, and understanding it helps decode the large `do_test()` switch without chasing numeric literals.
