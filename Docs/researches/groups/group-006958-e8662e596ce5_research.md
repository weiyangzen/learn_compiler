## `sources/llvm-project/llvm/test/MC/X86/SSE41-32.s`
- Purpose: MC-layer encoding test for 32-bit SSE4.1 instructions under `i386-unknown-unknown`, using `llvm-mc --show-encoding` piped to `FileCheck`.
- Important coverage: exercises many SSE4.1 opcodes across memory, absolute disp32, base/index/SIB, register, and immediate forms. Included families: `blend*`, `dpp*`, `extractps`, `insertps`, `movntdqa`, `mpsadbw`, `packusdw`, `pblend*`, `pcmpeqq`, `pextr*`, `phminposuw`, `pinsr*`, `pmax*`, `pmin*`, `pmovsx*`, `pmovzx*`, `pmuldq`, `pmulld`, `ptest`, `round*`.
- Configuration/details: immediate-bearing instructions validate the trailing imm8 byte; SSE4.1 opcode-map differences are visible (`0f 3a` vs `0f 38`), along with operand-size prefix `66`.
- Dependencies: relies on LLVM X86 MC parser, operand matcher, ModRM/SIB/displacement emitter, and FileCheck’s byte-for-byte matching.
- Integration role: acts as a regression net for assembler encoding selection in 32-bit mode, especially absolute-address encodings and instruction aliases that share similar opcode shapes.
- Risks/study notes: very broad opcode sampling, but mostly uses imm8 value `0` and one destination register (`%xmm1`), so semantic edge cases and immediate decoding variants are not explored.

## `sources/llvm-project/llvm/test/MC/X86/SSE41-64.s`
- Purpose: 64-bit companion to the SSE4.1 MC encoding coverage, run with `x86_64-unknown-unknown`.
- Important coverage: same instruction families as the 32-bit file, but focused on 64-bit addressing modes and register forms, including `pextrq`/`pinsrq` and REX-prefixed GPR destinations/sources such as `%r13d`, `%r15`.
- Configuration/details: validates 64-bit ModRM/SIB behavior, sign-extended 8-bit displacements (`64`, `-64`), RIP-less absolute disp32 memory syntax, and REX.W/REX.R/B prefix insertion where required.
- Dependencies: depends on the X86-64 MC encoder and operand-size logic, plus FileCheck for exact prefix/opcode validation.
- Integration role: ensures 64-bit-specific operand legalization and prefix emission do not regress when SSE4.1 instructions interact with extended GPRs or qword extraction/insertion.
- Risks/study notes: coverage is strong on addressing/prefix structure, but still repetitive on immediates and mostly uses `%xmm6`, so register-allocation diversity is limited.

## `sources/llvm-project/llvm/test/MC/X86/SSE42-32.s`
- Purpose: 32-bit MC encoding test for SSE4.2 instructions.
- Important coverage: checks `crc32b/w/l`, packed string compare instructions `pcmpestri/m`, `pcmpistri/m`, and `pcmpgtq`; also validates alias spellings like `pcmpestril` and `pcmpestrml`.
- Configuration/details: distinguishes opcode/prefix variants such as `f2 0f 38 f0/f1` for CRC32 widths and `66 0f 3a` encodings with trailing imm8 for the string-compare instructions.
- Dependencies: requires correct MC operand typing for byte/word/dword CRC sources and the XMM/memory/immediate forms of SSE4.2 string ops.
- Integration role: regression coverage for features that are easy to misencode because mnemonic width is encoded by prefixes and operand classes rather than by distinct instruction names alone.
- Risks/study notes: alias coverage is useful, but the tests stay on imm8 `0` and do not probe condition-code semantics, only encoding shape.

## `sources/llvm-project/llvm/test/MC/X86/SSE42-64.s`
- Purpose: 64-bit SSE4.2 encoding validation for CRC32 and packed string-compare instructions.
- Important coverage: extends CRC32 to `crc32q`, validates XMM string compare aliases with and without explicit qword forms (`pcmpestriq`, `pcmpestrmq`), and exercises extended registers like `%r13d`, `%r13`, `%r14*`.
- Configuration/details: checks REX prefix interactions for operand width and high registers, plus 64-bit addressing forms with `64`, `-64`, scaled index, and absolute disp32.
- Dependencies: relies on X86-64 MC logic for REX.W and register-class resolution, especially where the same mnemonic exists in 32-bit and 64-bit forms.
- Integration role: protects encoding decisions that differ subtly between `pcmpestri` and `pcmpestriq`, and between CRC32 widths sharing the same opcode family.
- Risks/study notes: useful for prefix correctness; less useful for semantic validation because all tests are encoding-only and mostly use a single immediate constant.

## `sources/llvm-project/llvm/test/MC/X86/SSE4a-32.s`
- Purpose: 32-bit MC encoding coverage for AMD SSE4a instructions.
- Important coverage: tests both immediate and register forms of `extrq`/`insertq`, plus non-temporal scalar stores `movntsd` and `movntss` across common 32-bit addressing modes.
- Configuration/details: distinguishes `66 0f 78/79` vs `f2 0f 78/79` encodings and verifies the two trailing imm8 bytes for the immediate forms.
- Dependencies: depends on mnemonic-to-opcode resolution for AMD-only instruction extensions in the X86 assembler backend.
- Integration role: catches regressions in rarely used ISA subsets that can be broken by refactors focused on Intel SSE families.
- Risks/study notes: narrow instruction set, but good at surfacing prefix confusion between scalar SSE stores and SSE4a bitfield instructions.

## `sources/llvm-project/llvm/test/MC/X86/SSE4a-64.s`
- Purpose: 64-bit SSE4a encoding test.
- Important coverage: same SSE4a instructions as the 32-bit file, but with extended XMM registers (`%xmm8`, `%xmm14`) and 64-bit addressing forms.
- Configuration/details: validates REX prefixes on XMM register operands and absolute disp32 memory forms for `movntsd`/`movntss`.
- Dependencies: uses the X86-64 MC encoder’s handling of high XMM registers and AMD SSE4a instruction selection.
- Integration role: verifies that AMD-only encodings remain correct when combined with 64-bit register extension rules.
- Risks/study notes: coverage is intentionally small; duplicated `movntss %xmm14, 485498096` lines suggest the test favors redundancy over breadth.

## `sources/llvm-project/llvm/test/MC/X86/SSEMXCSR-32.s`
- Purpose: 32-bit encoding test for MXCSR load/store instructions.
- Important coverage: `ldmxcsr` and `stmxcsr` across absolute, base, base+index, and displacement addressing forms.
- Configuration/details: validates the `0f ae /2` and `/3` ModRM opcode extensions through concrete byte sequences.
- Dependencies: requires correct MC emission of memory-only SSE control instructions.
- Integration role: low-level regression coverage for SSE control-state access, which is important for runtime/ABI-sensitive codegen paths even though this file is only an assembler test.
- Risks/study notes: no register forms exist here, so the file is mainly about ModRM/SIB coverage rather than opcode-family complexity.

## `sources/llvm-project/llvm/test/MC/X86/SSEMXCSR-64.s`
- Purpose: 64-bit counterpart for MXCSR load/store encoding checks.
- Important coverage: `ldmxcsr` and `stmxcsr` with 64-bit addressing, including `-64`/`64` displacements and absolute disp32 operands.
- Configuration/details: confirms that the same opcode-extension logic is preserved under x86-64 addressing rules.
- Dependencies: X86-64 MC encoder plus FileCheck byte matching.
- Integration role: protects a small but ABI-relevant instruction family used by code that manipulates SSE exception and rounding state.
- Risks/study notes: narrow scope; useful primarily as a sanity test for memory-address encoding in system/control instructions.

## `sources/llvm-project/llvm/test/MC/X86/SSE_PREFETCH-32.s`
- Purpose: 32-bit encoding test for SSE prefetch hints.
- Important coverage: `prefetchnta`, `prefetcht0`, `prefetcht1`, `prefetcht2` over typical memory addressing patterns.
- Configuration/details: checks the `/0`-`/3` ModRM opcode-extension selection within the shared `0f 18` opcode family.
- Dependencies: requires correct memory-only operand parsing and ModRM generation.
- Integration role: catches regressions where the assembler might confuse prefetch hint sub-opcodes or mishandle absolute-address forms.
- Risks/study notes: semantic behavior of prefetch is not testable here; this is purely an encoding differentiation test.

## `sources/llvm-project/llvm/test/MC/X86/SSE_PREFETCH-64.s`
- Purpose: 64-bit prefetch hint encoding coverage.
- Important coverage: same four prefetch mnemonics, with x86-64 address forms and signed byte displacements.
- Configuration/details: validates `0f 18` opcode-extension mapping under 64-bit ModRM/SIB rules.
- Dependencies: X86-64 MC encoder and FileCheck.
- Integration role: ensures memory-address lowering stays correct for one-byte hint sub-opcodes that are easy to alias incorrectly.
- Risks/study notes: limited to canonical forms; no AVX-prefetch or newer hint families appear here.

## `sources/llvm-project/llvm/test/MC/X86/SSSE3-32.s`
- Purpose: broad 32-bit SSSE3 encoding test.
- Important coverage: tests both MMX and XMM forms for `pabs*`, `palignr`, `phadd*`, `phsub*`, `pmaddubsw`, `pmulhrsw`, `pshufb`, `psign*` over many addressing modes.
- Configuration/details: highlights the MMX/XMM split via absence/presence of `66` prefix, and validates immediate-bearing `palignr` with trailing imm8.
- Dependencies: relies on operand-class resolution between `%mm` and `%xmm`, opcode-map selection (`0f 38` vs `0f 3a`), and 32-bit addressing emission.
- Integration role: important regression net because SSSE3 instructions often exist in parallel MMX and XMM encodings that can be mismatched by parser or matcher changes.
- Risks/study notes: great structural coverage, but instruction semantics and saturation behavior are out of scope; immediate space for `palignr` is only sampled at zero.

## `sources/llvm-project/llvm/test/MC/X86/SSSE3-64.s`
- Purpose: 64-bit SSSE3 encoding coverage for both MMX and XMM forms.
- Important coverage: same SSSE3 families as the 32-bit file, adapted to 64-bit addressing and registers `%mm4` / `%xmm6`.
- Configuration/details: validates absolute disp32, signed 8-bit displacement, SIB addressing, and MMX vs XMM prefix differences in x86-64 mode.
- Dependencies: depends on X86-64 MC address encoding plus correct operand-class dispatch for MMX/XMM instruction twins.
- Integration role: useful for preventing silent drift in the older MMX path, which may receive less day-to-day exercise than SSE/XMM code.
- Risks/study notes: still encoding-only; no coverage of illegal combinations or feature gating beyond successful encoding.

## `sources/llvm-project/llvm/test/MC/X86/SVM-32.s`
- Purpose: 32-bit encoding test for AMD SVM virtualization instructions.
- Important coverage: `clgi`, `invlpga`, `skinit`, `stgi`, `vmload`, `vmmcall`, `vmrun`, `vmsave`, with both explicit and omitted operand spellings where accepted.
- Configuration/details: all encodings are fixed short opcodes in the `0f 01 d8`-`df` range; the file also checks that some operands are syntactic sugar rather than encoding differences.
- Dependencies: depends mainly on parser acceptance and mnemonic-to-fixed-opcode mapping.
- Integration role: protects rarely used virtualization instructions that can regress in assembler tables without broad downstream visibility.
- Risks/study notes: no memory operands here; main value is alias/parser coverage, not ModRM complexity.

## `sources/llvm-project/llvm/test/MC/X86/SVM-64.s`
- Purpose: 64-bit SVM encoding test.
- Important coverage: same instruction set as the 32-bit file, but with `%rax` where applicable for operand spelling.
- Configuration/details: confirms these opcodes are mode-stable and that explicit operand spellings do not alter encoding.
- Dependencies: parser/matcher tables for AMD SVM instructions.
- Integration role: ensures 64-bit syntax remains accepted for virtualization instructions whose encodings are largely fixed and operand-light.
- Risks/study notes: very small test surface; mostly guards mnemonic availability and fixed opcode stability.

## `sources/llvm-project/llvm/test/MC/X86/VMFUNC-32.s`
- Purpose: minimal 32-bit encoding test for Intel `vmfunc`.
- Important coverage: one instruction, one fixed encoding `0f 01 d4`.
- Dependencies: parser and fixed-opcode emission only.
- Integration role: acts as a canary for instruction-table presence.
- Risks/study notes: tiny scope; if operand rules or feature gating change, this file alone will not explain broader behavior.

## `sources/llvm-project/llvm/test/MC/X86/VMFUNC-64.s`
- Purpose: minimal 64-bit counterpart for `vmfunc`.
- Important coverage: same fixed encoding as 32-bit mode.
- Dependencies: parser and fixed-opcode tables.
- Integration role: confirms mode-independent availability in the assembler frontend.
- Risks/study notes: essentially a smoke test, not a broad regression harness.

## `sources/llvm-project/llvm/test/MC/X86/VTX-32.s`
- Purpose: 32-bit MC encoding coverage for Intel VMX instructions.
- Important coverage: descriptor-based invalidation (`invept`, `invvpid`), VMCS pointer/state ops (`vmclear`, `vmptrld`, `vmptrst`, `vmxon`), control transfers (`vmcall`, `vmlaunch`, `vmresume`, `vmxoff`), and register/memory transfer ops (`vmreadl`, `vmwritel`).
- Configuration/details: exercises fixed opcodes, ModRM opcode extensions, memory-only operands, and register-vs-memory forms for `vmreadl`/`vmwritel`; also includes both positive and negative large displacements.
- Dependencies: relies on X86 MC support for VMX system instructions, including specialized operand constraints and 32-bit addressing.
- Integration role: important for low-level system software and hypervisor tooling; these instructions are easy to break because they sit outside common compiler code paths.
- Risks/study notes: one `vmxon` check line is visibly truncated before a corrected duplicate appears, so the file also reflects historical fragility in hand-written FileCheck expectations.

## `sources/llvm-project/llvm/test/MC/X86/VTX-64.s`
- Purpose: 64-bit VMX encoding coverage.
- Important coverage: same VMX families as the 32-bit file, adapted to `%r15` and `vmreadq`/`vmwriteq` forms plus x86-64 addressing.
- Configuration/details: validates REX prefixes on high GPRs, fixed VMX opcodes, and memory-only encodings such as `vmclear`/`vmxon`.
- Dependencies: X86-64 MC encoder, especially for register extension and qword VMCS transfer forms.
- Integration role: protects the assembler interface used by 64-bit hypervisor/runtime code where exact opcode and operand-width selection is critical.
- Risks/study notes: strong on structural encoding; no coverage of invalid privilege/mode cases since MC tests stop at assembly.

## `sources/llvm-project/llvm/test/MC/X86/X86_64-pku.s`
- Purpose: fixed-encoding smoke test for x86-64 protection keys instructions.
- Important coverage: `rdpkru` and `wrpkru`.
- Configuration/details: validates exact encodings `0f 01 ee` and `0f 01 ef`.
- Dependencies: parser support for PKU mnemonics and fixed opcode tables.
- Integration role: keeps a small but security-relevant ISA extension represented in MC tests.
- Risks/study notes: extremely narrow; no operand handling exists, so this is only a mnemonic/encoding presence test.

## `sources/llvm-project/llvm/test/MC/X86/X87-32.s`
- Purpose: large 32-bit x87/FPU MC encoding suite covering arithmetic, comparisons, loads/stores, integer conversion, environment/state save/restore, constants, and stack-register forms.
- Important coverage: mixes memory forms (`fadd*`, `fdiv*`, `fi*`, `fld*`, `fst*`, `frstor`, `fnsave`, `fnst*`, etc.), stack-register forms (`%st`, `%st(4)`), and fixed no-operand instructions (`fsin`, `fsqrt`, `fprem`, `wait`, `fninit`, many others).
- Configuration/details: heavily exercises ModRM/SIB/displacement encoding for memory operands, opcode differences between `s`/`l`/`ll`/`t` widths, reversed arithmetic variants (`fsubr*`, `fdivr*`), and pop/non-pop stack forms (`faddp`, `fstp`, `fucompp`).
- Dependencies: depends on mature x87 parser logic, operand-width dispatch, legacy opcode tables, and exact textual pretty-printing from `llvm-mc --show-encoding`.
- Integration role: this is a foundational regression file for legacy floating-point support, assembler compatibility, and ABI-relevant state-management instructions.
- Risks/study notes: breadth is excellent, but only 32-bit mode is visible here; the file is hand-maintained and repetitive, so expectation drift or copy/paste mistakes are plausible.
