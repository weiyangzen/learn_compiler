## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve.s` (chunk)

This chunk is a large positive-coverage assembler test for AArch64 SVE syntax in `gas`. It enumerates many accepted spellings and operand forms rather than implementing logic: the file’s role is to make the assembler accept valid mnemonics, aliases, predicates, element widths, immediates, and addressing modes for SVE instructions.

Visible coverage is especially heavy on:
- Prefetch instructions: `prfb`, `prfd`, `prfh`, `prfw` with cache-policy names (`pldl1keep`, `pstl3strm`, etc.) and numeric prefetch opcodes (`#6`, `#15`).
- Predicate operations: `ptest`, `ptrue`, `ptrues`, `punpkhi`, `punpklo`, `rdffr`, `rdffrs`, `setffr`.
- Data transforms and arithmetic: `rbit`, `rev`, `revb`, `revh`, `revw`, `sabd`, `saddv`, `scvtf`, `sdiv`, `sdivr`, `sdot`, `sel`, `smax/smin`, `smaxv/sminv`, `smulh`, `splice`, `sqadd`, `sqsub`.
- Vector-length-scaled scalar/vector counters: `sqdecb/sqdecd/sqdech/sqdecw`, `sqincb/sqincd/sqinch/sqincw`, `sqdecp/sqincp`.
- Memory stores: `st1b`, `st1d`, `st1h`, `st1w` across many addressing forms.

Important syntax/configuration patterns visible here:
- Case-insensitivity is explicitly tested by pairing lowercase and uppercase spellings.
- Multiple lane suffixes are exercised: `.b`, `.h`, `.s`, `.d` on both predicate and vector operands.
- Predicate register variation is broad but bounded (`p0`, `p2`, `p7`, `p15` appear repeatedly).
- Addressing coverage is systematic:
  - scalar + scalar: `[x0,x4]`, `[x0,x30,lsl #N]`
  - scalar + vector-indexed: `[x0,z0.s,uxtw]`, `[x0,z0.d,sxtw #3]`, `[x0,z0.d,lsl #2]`
  - vector base/index forms: `[z0.s,#0]`, `[z0.d,#120]`
  - VL-scaled immediates: `[x0,#0,mul vl]`, signed edges like `#31`, `#-32`
- Enumerated VL-pattern operands are heavily tested: `pow2`, `vl1` through `vl256`, `mul3`, `mul4`, `all`, plus raw immediates like `#14`..`#28`.
- Some store mnemonics are checked in both compact and brace-wrapped forms, e.g. `st1b z0.b, ...` and `st1b {z0.b}, ...`, implying parser normalization expectations.

Dependencies and integration role:
- This source depends on GAS’s AArch64/SVE parser, operand classifier, and instruction encoder tables; the test is only meaningful in that assembler/testsute context.
- The chunk is effectively an ABI/encoding regression net: if operand parsing, mnemonic alias handling, immediate-range validation, or address-mode matching changes, this file should catch it.
- The structure suggests auto-generated or mechanically expanded coverage, which is common for ISA syntax validation suites.

Risks and maintenance notes:
- Because this is dense enumerative coverage, accidental edits can silently remove important operand combinations without obvious semantic clues.
- The chunk appears almost entirely positive tests; invalid-form coverage likely lives elsewhere, so this file alone cannot prove rejection behavior.
- Repetition increases review difficulty; when changing AArch64 SVE parsing rules, verify the exact affected families rather than spot-checking a few lines.
- The visible chunk is partial, so conclusions should stay limited to syntax coverage patterns, not overall file completeness or surrounding test harness behavior.

Study notes:
- Read this as a grammar/encoding matrix, not as executable algorithmic code.
- Group instructions by operand shape to understand intent faster: prefetch, predicate control, vector arithmetic, VL-count instructions, then memory stores.
- The immediate/value choices highlight boundary testing: small defaults, maximum named patterns, signed VL offsets, and lane-index extremes.
- The repeated upper/lowercase pairs and optional syntax variants are a strong signal that assembler canonicalization behavior is part of the contract being tested.
