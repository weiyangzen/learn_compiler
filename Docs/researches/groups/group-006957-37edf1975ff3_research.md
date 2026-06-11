## `sources/llvm-project/llvm/test/MC/X86/SSE2-32.s`
Purpose: a large MC encoding regression test for 32-bit AT&T-syntax SSE2 instructions. The `RUN` line drives `llvm-mc -triple i386-unknown-unknown --show-encoding` and each `FileCheck` pair asserts both the pretty-printed instruction and exact emitted bytes.

Important symbols/configuration: the file systematically varies one instruction across memory forms (`disp32(base,index,scale)`, `disp32(base)`, absolute `disp32`, small displacement, bare base), plus register-to-register forms. It covers packed/scalar FP (`addpd`, `addsd`, `comisd`, `sqrtpd`, `subsd`), conversions (`cvt*`, `cvtt*`, `cvtsi2sdl`), data movement (`movapd`, `movdqa`, `movdqu`, `movsd`, `movq`), integer SIMD ops (`padd*`, `psub*`, `pmul*`, `pack*`, `punpck*`, `psll*`, `psrl*`, `psra*`, `pxor`), and SSE2 fences / streaming ops (`lfence`, `mfence`, `maskmovdqu`, `movntdq`, `movntpd`). Immediate-bearing encodings are checked explicitly for compare/shuffle/shift forms like `cmpeq*`, `pinsrw`, `pshufd`, `shufpd`.

Dependencies/integration role: depends only on LLVM MC’s X86 assembler path plus `FileCheck`. It acts as a byte-level contract for opcode prefix selection (`0x66`, `0xf2`, `0xf3`), ModRM/SIB/displacement encoding, and MMX-vs-XMM opcode variants where both exist (`paddq`, `pmuludq`, `psubq`).

Risks: the file is highly repetitive and likely brittle to any printing-format change; a copy/paste mismatch between mnemonic and checked bytes would be hard to spot manually. Coverage is wide for encoding forms, but it does not test execution semantics, decoder round-trips, or diagnostics.

Study notes: this file is useful as a prefix/opcode map for SSE2. Visible patterns include `0x66` on many packed-double and integer XMM ops, `0xf2` on many scalar-double forms, `0xf3` on some conversion/move forms, and appended imm8 bytes on compare/shuffle instructions.

## `sources/llvm-project/llvm/test/MC/X86/SSE2-64.s`
Purpose: the 64-bit companion to the SSE2 MC encoder test. It verifies the same style of `llvm-mc` byte emission, but under `-triple x86_64-unknown-unknown`.

Important symbols/configuration: compared with the 32-bit file, the addressing set is tuned to x86-64 forms: absolute `disp32`, `(%rdx)`, `64(%rdx)`, `64(%rdx,%rax)`, `±64(%rdx,%rax,4)`. The file also checks REX-sensitive register encodings using `%xmm6`, `%mm4`, `%r13d`, `%r15`, and both 32-bit and 64-bit scalar-conversion destinations/sources (`cvtsd2si`, `cvttsd2si`, `cvtsi2sdl`, `cvtsi2sdq`, `movd`, `movq`, `movmskpd`, `pmovmskb`, `pextrw`, `pinsrw`, `movntil`). Instruction families otherwise mirror the 32-bit SSE2 coverage: arithmetic, compares, conversions, loads/stores, pack/unpack, shifts, logical ops, fences, and non-temporal stores.

Dependencies/integration role: depends on the X86-64 MC encoder and `FileCheck`. Its main integration value is validating 64-bit-specific encoding details absent from the 32-bit file: REX prefixes, register-number extension, 64-bit GPR forms, and x86-64 addressing encodings.

Risks: same duplication/brittleness issues as the 32-bit test, plus extra sensitivity to REX-bit mistakes. Because many checks differ only by one prefix or ModRM nibble, regressions are easy to introduce and difficult to review casually.

Study notes: this file is a good reference for how x86-64 SSE2 encoding changes when GPRs cross into extended-register space. The visible `0x44`/`0x4c` REX prefixes on `%r13d`/`%r15` cases are the most obvious added dimension versus the 32-bit version.

## `sources/llvm-project/llvm/test/MC/X86/SSE3-32.s`
Purpose: a smaller 32-bit MC encoding regression test for SSE3-era instructions and x87 integer-store-with-truncation forms.

Important symbols/configuration: the file follows the same `RUN`/`FileCheck` structure as the SSE2 tests. It covers SSE3 vector ops (`addsubpd`, `addsubps`, `haddpd`, `haddps`, `hsubpd`, `hsubps`), unaligned/dup loads (`lddqu`, `movddup`, `movshdup`, `movsldup`), and the system instructions `monitor`/`mwait`. It also includes x87 truncating integer stores `fisttpl`, `fisttpll`, and `fisttps` across the same 32-bit memory-addressing variants used elsewhere.

Dependencies/integration role: depends on LLVM MC’s 32-bit X86 encoder and `FileCheck`. It complements the SSE2 file by validating newer opcode/prefix combinations, especially the SSE3 use of `0xf2`/`0xf3` prefixes for horizontal ops and duplication loads.

Risks: this file mixes SSE3 and x87/system instructions, so a regression in one area can be masked by the file’s broad theme. As with the other tests, it checks encoding only, not privilege/runtime behavior for `monitor`/`mwait`.

Study notes: useful points here are the prefix distinctions among related SSE3 ops: `addsubpd` uses `0x66`, `addsubps` uses `0xf2`, `movddup` uses `0xf2`, and `movshdup`/`movsldup` use `0xf3`. The x87 `fisttp*` coverage also shows that SSE3 test scope is not limited to XMM instructions.

## `sources/llvm-project/llvm/test/MC/X86/SSE3-64.s`
Purpose: the x86-64 version of the SSE3 MC encoding checks, validating the same instruction families under 64-bit addressing and register rules.

Important symbols/configuration: it tests `addsub*`, `hadd*`, `hsub*`, `lddqu`, `movddup`, `movshdup`, `movsldup`, `monitor`, `mwait`, plus x87 `fisttp*` memory stores. Addressing coverage mirrors the SSE2-64 pattern: absolute `disp32`, base-only, base+index, and signed 8-bit displacements on scaled-index forms. Register forms use `%xmm6`; x87/system instructions are memory-only or operand-free as expected from the visible syntax.

Dependencies/integration role: depends on the x86-64 MC encoder and `FileCheck`. Its role is to ensure SSE3-specific prefixes/opcodes and x86-64 addressing encodings coexist correctly, especially for instructions that also exist in the 32-bit SSE3 file.

Risks: narrower than the SSE2-64 file, but still vulnerable to copy/paste byte mismatches. `monitor`/`mwait` are checked only as assembled bytes, so any behavioral or privilege-level issues are outside scope.

Study notes: the main value is comparative study against `SSE3-32.s`: the instruction set coverage is nearly parallel, but the byte differences isolate x86-64 addressing behavior rather than opcode behavior.
