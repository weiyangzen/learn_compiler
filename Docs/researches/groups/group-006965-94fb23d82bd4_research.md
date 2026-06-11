## `sources/llvm-project/llvm/test/MC/X86/avx-32-att.s`

Purpose: exhaustive MC-layer regression test for 32-bit X86 AVX-family instruction encoding in AT&T syntax. It verifies that `llvm-mc -triple i386-unknown-unknown --show-encoding` prints both the normalized mnemonic and the exact byte encoding expected by `FileCheck`.

Important symbols/configuration: the only “logic” is in `// RUN:` and `// CHECK:` directives plus the assembly corpus. Coverage spans scalar/vector FP ops, logic ops, shuffles, compares, moves, converts, packed integer arithmetic, SSE4.1/4.2-style VEX forms, AES/PCLMUL, broadcasts, inserts/extracts, mask moves, gather-adjacent AVX forms, and 128/256-bit `xmm`/`ymm` encodings. It explicitly tests alias normalization (`vcvtsi2ss` vs `vcvtsi2ssl`, `vpcmpestrm`/`vpcmpestrml`), immediate handling (`$0x81`, `$-128`, `$255`), and both 2-byte (`0xc5`) and 3-byte (`0xc4`) VEX encodings.

Dependencies: relies on LLVM’s X86 MC assembler/parser, AT&T operand-order rules, VEX encoder selection, and FileCheck’s exact-string matching. The file is tightly coupled to instruction definitions and operand-printing behavior in the X86 backend.

Integration role: this is a backend conformance fence. If instruction tables, mnemonic aliases, operand canonicalization, or VEX-prefix selection change, this file should catch regressions before they affect assembler users or downstream binary tooling that depends on exact encodings.

Risks: the file is very large and repetitive, so local failures can be hard to isolate. Exact textual checks make it brittle to intentional pretty-printing changes. Because it is example-driven, gaps can still exist for unlisted operands/addressing forms even with broad opcode coverage.

Study notes: useful patterns include how opcode maps differ by element type (`ps/pd/ss/sd`), how memory operands change ModRM/SIB/displacement bytes, how compare predicates map to the final immediate byte, and where 3-byte VEX is required for newer extensions or non-default register/prefix combinations. The tail tests around sign extension vs raw 8-bit immediates are specifically guarding assembler semantics, not just encoding bytes.

## `sources/llvm-project/llvm/test/MC/X86/avx-64-att.s`

Purpose: 64-bit companion regression test for AVX-family encoding in AT&T syntax. It validates `llvm-mc -triple x86_64-unknown-unknown --show-encoding` output for extended registers, 64-bit addressing, 64-bit GPR conversions, and AVX/AVX2-era encodings that are specific to or meaningfully different on x86_64.

Important symbols/configuration: same `RUN`/`CHECK` harness, but the corpus stresses high registers (`xmm8+`, `ymm8+`, `r8+`), RIP-relative and stack-relative addressing, mixed 32-bit/64-bit address forms, gather instructions, `vpextrq`/`vpinsrq`, forced `{vex3}` encodings, and alias-sensitive moves such as `vmovq`/`vmovd`. Many checks exist mainly to prove correct VEX prefix byte selection when R/X/B/W bits are involved.

Dependencies: depends on LLVM X86 MC parsing/encoding for 64-bit mode, especially register-extension handling, address-size overrides (`0x67` cases), VEX2 vs VEX3 selection, and canonical pretty-printing of AT&T syntax. FileCheck again locks the backend’s emitted mnemonic and byte stream.

Integration role: this file protects the x86_64 MC encoder against regressions that do not appear in 32-bit mode, especially around high-register access, 64-bit scalar integer conversions, complex SIB encodings, gather addressing, and explicit VEX3 requests. It is effectively a spec-by-example for many edge encodings in LLVM’s assembler.

Risks: same brittleness as the 32-bit file, with extra sensitivity to register-numbering and prefix-selection changes. The breadth is valuable, but the monolithic layout makes maintenance expensive and can obscure why a specific encoding variant is present.

Study notes: focus on how high registers force different VEX prefix bytes, when W/L bits matter, and how the same mnemonic can intentionally encode differently under `{vex3}`. The gather, extract/insert, and mixed-width conversion cases are especially good references for ABI/binary-tooling work because they exercise operand-size, address-size, and register-extension interactions simultaneously.
