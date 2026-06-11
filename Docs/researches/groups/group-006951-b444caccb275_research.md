## `sources/llvm-project/llvm/test/MC/X86/AVX2-32.s`

Purpose: MC-layer regression test for 32-bit X86 AVX2 assembly encoding. The `RUN:` line drives `llvm-mc -triple i386-unknown-unknown --show-encoding` and pipes output to `FileCheck`, so this file verifies that parsing plus machine-code emission match exact expected bytes for a large AVX2 instruction surface.

Important symbols/configuration:
- `// RUN:` fixes the target mode to 32-bit i386 and requests printed encodings.
- `// CHECK:` lines assert both pretty-printed instruction spelling and exact byte arrays.
- The file systematically varies addressing forms for the same opcode families: scaled indexed memory `disp(base,index,scale)`, base-only, absolute disp32, small displacement, register-only, and immediate-bearing forms.
- Covered instruction groups visible here include broadcasts, inserts/extracts, packed arithmetic, compares, blends, permutations, shifts, mask moves, sign/zero-extends, min/max, unpack/shuffle, and logical ops across `xmm`/`ymm`.

Dependencies:
- Depends on LLVM MC’s X86 assembler/parser, AVX2/VEX encoding logic, operand printer, and `FileCheck`.
- The test implicitly depends on 32-bit address encoding rules, including absolute memory operands and ModRM/SIB/displacement selection.

Integration role:
- Acts as a conformance net for backend encoding changes in `llvm-mc` and related X86 MC code.
- The repetition across many opcodes suggests this is meant to catch table-driven regressions: wrong VEX prefix bits, operand-order bugs, incorrect lane width selection, bad immediate placement, or 32-bit memory operand formatting drift.

Risks:
- Very high maintenance cost: exact byte assertions are precise but brittle if printer spelling or accepted canonical formatting changes.
- Because it is a monolithic positive test, failures may be noisy and localization can be slow.
- Coverage is broad but shallow per opcode: it checks encodings, not semantic execution, decoding round-trip, diagnostics, or feature gating behavior.
- Heavy duplication increases the chance of copy/paste mistakes in checks that still look plausible.

Study notes:
- Read it as a pattern catalog, not line-by-line: each opcode family is exercised across the same operand matrix.
- Watch the distinction between 2-byte VEX (`0xc5...`) and 3-byte VEX (`0xc4...`) encodings; the file is useful for seeing when extra prefix state is needed.
- The repeated large positive/negative displacements are there to force full disp32 encodings and stress SIB handling in 32-bit mode.
- Register-width pairing is intentional: some instructions are checked for both `xmm` and `ymm`, showing where AVX2 extends prior vector forms versus introducing new YMM-only behavior.
