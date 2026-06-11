## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vop3c-fake16.s`

Partial view of an LLVM AMDGPU MC assembly test for GFX12 VOP3C compare instructions. The visible chunk is a large matrix of assembly cases paired with `FileCheck`-style expectations for successful encodings and operand-validation failures.

Purpose: validates parsing, operand legality, and binary encodings for many `v_cmp_*_e64` instructions across integer and floating compare forms. Covered visible families include `v_cmp_lt_*`, `v_cmp_ne_*`, `v_cmp_neq_*`, `v_cmp_nge_*`, `v_cmp_ngt_*`, `v_cmp_nle_*`, `v_cmp_nlg_*`, `v_cmp_nlt_*`, `v_cmp_o_*`, and `v_cmp_u_*`, with suffixes such as `i16`, `i32`, `i64`, `u16`, `u32`, `u64`, `f16`, `f32`, and `f64`.

Important configuration/symbols: test prefixes `GFX12`, `W32`, `W64`, `W32-ERR`, and `W64-ERR` encode expected behavior for GFX12 and wave32/wave64 modes. The chunk repeatedly checks that scalar single-register destinations like `s5`, `s105`, `ttmp15`, `vcc_lo`, and `vcc_hi` are accepted in `W32` but rejected in `W64`, while register-pair destinations like `s[10:11]`, `s[104:105]`, `ttmp[14:15]`, and `vcc` are accepted in `W64` but rejected in `W32`. `null` is also tested as a destination in architecture-wide `GFX12` checks.

Dependencies/integration role: this file integrates with LLVM’s MC assembler/disassembler test flow through inline assembly plus expected diagnostic/encoding comments. The expected encodings are byte arrays, so the test is ABI/binary-tooling relevant: it locks down exact instruction opcode fields, operand encodings, literal immediate placement, modifier bits, and wave-size-dependent destination-register validation.

Notable operand coverage: visible cases exercise scalar registers, vector registers, register tuples, special operands (`exec`, `exec_lo`, `exec_hi`, `vcc`, `vcc_lo`, `vcc_hi`, `m0`, `src_scc`, `null`), trap temporaries (`ttmp15`, `ttmp[14:15]`), inline constants (`-1`, `0.5`), and literal immediates (`0xfe0b`, `0xaf123456`). Floating compare forms additionally test source modifiers such as negation, absolute value, combined `-|...|`, and `clamp`.

Risks: the file is highly repetitive and encoding-sensitive, so mechanical edits can silently desynchronize instruction text, expected bytes, and expected diagnostic line references. The wave32/wave64 split is especially fragile because the same textual pattern often flips from accepted to rejected solely based on destination register width. Literal-immediate encodings also differ by operand size and placement, making copy/paste errors hard to spot without running the MC tests.

Study notes: read this as a generated or table-driven conformance matrix rather than hand-authored algorithmic code. The key behavior under test is that VOP3C compare results use different destination register widths depending on wave mode, while source operands support broad scalar/vector/special-register forms and, for floating compares, VOP3 source modifiers.
