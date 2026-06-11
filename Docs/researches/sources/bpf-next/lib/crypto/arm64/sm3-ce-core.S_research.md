# Research: sources/bpf-next/lib/crypto/arm64/sm3-ce-core.S

Source group: `group-003960-0321e2f1785a`
Grouped report: `Docs/researches/groups/group-003960-0321e2f1785a_research.md`

## `sources/bpf-next/lib/crypto/arm64/sm3-ce-core.S`
- Purpose: arm64 SM3 transform using ARMv8.2 SM3 instructions.
- Important symbols: custom instruction macros `sm3partw1`, `sm3partw2`, `sm3ss1`, `sm3tt1a/b`, `sm3tt2a/b`; `round` and `qround`; exported `sm3_ce_transform`; `.Lt` stores the two SM3 T constants.
- Dependencies/config: requires the SM3 extension; state is byte-reversed on load/store to match instruction expectations.
- Integration role: preferred SM3 backend chosen by `sm3.h` when the SM3 feature is present.
- Risks: `qround` mutates message schedule vectors while advancing state, so the dependency graph is dense. Endianness handling is split between full-word `rev32` on input and `rev64`/`ext` on state.
- Study notes: the transform processes four rounds at a time through `qround`, pairing message expansion and state update similarly to SHA CE backends.
