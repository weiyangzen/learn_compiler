# Research: sources/bpf-next/crypto/cast5_generic.c

Source group: `group-000970-ab7d76703d5e`
Grouped report: `Docs/researches/groups/group-000970-ab7d76703d5e_research.md`

## `sources/bpf-next/crypto/cast5_generic.c`
- Generic CAST-128/CAST5 cipher implementation with RFC2144-style round functions, additional S-box tables (`s5`-`sb8`), key schedule generation, and exported helpers `__cast5_encrypt()`, `__cast5_decrypt()`, and `cast5_setkey()`. The `rr` field in `struct cast5_ctx` selects the reduced 12-round variant for keys `<= 80` bits.
- Integration is as `cast5-generic` plus exported core functions that other code can reuse. Risks/study notes: round count depends on key length, key bytes are padded with zeros before schedule generation, and the dense macroized key schedule is the main place to study for maintenance or verification.
