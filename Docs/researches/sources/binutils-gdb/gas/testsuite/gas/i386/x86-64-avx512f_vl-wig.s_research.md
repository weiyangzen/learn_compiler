# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512f_vl-wig.s

Source group: `group-000246-df59e13251a6`
Grouped report: `Docs/researches/groups/group-000246-df59e13251a6_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512f_vl-wig.s`
Purpose: positive tests for 64-bit `AVX512{F,VL}` WIG-class widening move instructions, covering sign/zero extension operations and stressing compressed-displacement boundaries for XMM/YMM destinations.

Important symbols/configuration:
- `_start` is only a test anchor.
- Covered mnemonics: `vpmovsxbd`, `vpmovsxbq`, `vpmovsxwd`, `vpmovsxwq`, `vpmovzxbd`, `vpmovzxbq`, `vpmovzxwd`, `vpmovzxwq`.
- Each instruction is tested with register source and memory source, optional `{k7}` and `{k7}{z}` masking, positive and negative displacement edges, and both XMM and YMM destination widths.
- Comments labelled `Disp8` mark cases intended to fit EVEX compressed displacement; adjacent non-`Disp8` cases sit just outside the boundary.
- Intel syntax restates the same cases with explicit memory sizes like `DWORD PTR`, `QWORD PTR`, `XMMWORD PTR`, which is important because the source element count changes with destination width.

Dependencies:
- Depends on GAS correctly resolving WIG EVEX encodings, opmask handling, destination-width-dependent memory operand sizing, and compressed-displacement scaling.
- Strongly tied to the backend’s operand-size and disp8*N rules; this file stresses those rules more than raw mnemonic diversity.

Integration role:
- Serves as a detailed boundary/regression test for widening moves, where encoding correctness depends on both element semantics and destination vector width.

Risks:
- These cases are easy to mis-maintain because the legality of `Disp8` comments depends on exact scaling factors; a small backend rule change can invalidate many expectations.
- The file only covers acceptance/encoding surfaces visible in source; it does not validate execution semantics.
- Repetition across sign/zero-extending families increases the chance of copy/paste inconsistencies, especially in explicit Intel memory sizes.

Study notes:
- The key pattern is boundary pairing: e.g. `508` vs `512`, `1016` vs `1024`, `2032` vs `2048`, plus matching negative offsets.
- Watch how source memory size changes between XMM and YMM destinations for the same mnemonic family.
- This file is the clearest example here of GAS tests being about encoding math, not just mnemonic recognition.
