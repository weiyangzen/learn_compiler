## `sources/llvm-project/llvm/test/MC/X86/avx10.2satcvt-64-intel.s`
Purpose: MC-layer encoding test for 64-bit Intel-syntax AVX10.2 saturating convert instructions. The `RUN:` line drives `llvm-mc` with `-triple x86_64`, Intel syntax, and `--show-encoding`, then checks exact disassembly/byte output with `FileCheck`.

Important symbols/configuration:
- No functions or macros; the test body is a catalog of instruction forms.
- Instruction families covered here include `vcvtbf162ibs/iubs`, `vcvtph2ibs/iubs`, `vcvtps2ibs/iubs` and their truncating `vcvtt*` variants.
- Variants exercise vector widths `xmm/ymm/zmm`, masking `{k7}`, zeroing `{z}`, SAE/rounding modifiers where legal (`{rn-sae}`, `{rz-sae}`, `{sae}`), register/register, register/memory, and broadcast memory forms like `{1to8}`, `{1to16}`, `{1to32}`.
- Addressing probes include large positive displacements, negative displacements, scaled-index addressing, and RIP-relative broadcast loads.

Dependencies/integration role:
- Depends on LLVM MC’s X86 assembler/parser, EVEX encoder, pretty-printer, and FileCheck matching.
- Acts as a syntax-specific regression test for AVX10.2 sat-convert opcodes and EVEX bitfields in Intel syntax on x86_64.

Risks:
- Coverage is wide but purely encoding-oriented; it does not validate semantic execution.
- Because expected bytes are literal, any assembler syntax or formatting change can break the test even if instruction semantics stay correct.
- The file is long and repetitive, so omissions or copy/paste mistakes are easy to miss.

Study notes:
- The opcode progression is useful: `0x68/0x69/0x6a/0x6b` separate truncating vs non-truncating and signed vs unsigned destinations.
- EVEX P2/P3 byte changes clearly encode width, masking, zeroing, broadcast, and SAE/rounding.
- Memory tests intentionally hit compressed-displacement boundaries for different lane widths.

## `sources/llvm-project/llvm/test/MC/X86/avx10_2ni-32-intel.s`
Purpose: 32-bit Intel-syntax MC encoding test for AVX10.2/VNNI-style instructions, covering FP16 VNNI, INT8 VNNI, INT16 VNNI, and `vmpsadbw`. It validates exact encodings under `llvm-mc -triple i386`.

Important symbols/configuration:
- `RUN:` uses `-x86-asm-syntax=intel -output-asm-variant=1 --show-encoding`.
- Major instruction groups:
  - FP16 VNNI: `vdpphps`
  - INT8 VNNI: `vpdpbssd`, `vpdpbssds`, `vpdpbsud`, `vpdpbsuds`, `vpdpbuud`, `vpdpbuuds`
  - INT16 VNNI: `vpdpwsud`, `vpdpwsuds`, `vpdpwusd`, `vpdpwusds`, `vpdpwuud`, `vpdpwuuds`
  - `vmpsadbw` with immediate operand `123`
- Each group covers register forms, masked/zero-masked forms, memory operands, broadcasts, and `xmm/ymm/zmm` widths.
- A notable pattern is mixed legacy VEX and EVEX expectations: unmasked `xmm/ymm` VNNI INT8/INT16 forms often use VEX, while masked or `zmm` forms require EVEX.

Dependencies/integration role:
- Exercises assembler recognition of AVX10.2 new-instruction encodings in 32-bit mode, including operand-size-dependent broadcast rules and immediate encoding.
- Serves as a regression suite for Intel-syntax parsing and for mode-sensitive address encoding on i386.

Risks:
- Encoding expectations are architecture-mode specific; porting or refactoring parser/encoder logic can easily regress only 32-bit cases.
- Mixed VEX/EVEX expectations are subtle and easy to accidentally normalize incorrectly.
- The file is incomplete semantically by design: it checks encode/disassemble stability, not execution behavior or feature gating diagnostics.

Study notes:
- Compare unmasked `vpdp*` `xmm/ymm` forms against masked ones to see when EVEX becomes mandatory.
- Broadcast arity scales with vector width, e.g. `{1to4}`, `{1to8}`, `{1to16}`.
- `vmpsadbw` is a useful contrast case because it adds an immediate byte while still following the same width/mask/addressing matrix.

## `sources/llvm-project/llvm/test/MC/X86/avx10_2ni-64-att.s`
Purpose: 64-bit AT&T-syntax companion to the previous AVX10.2 NI test. It validates the same instruction families and encoding rules, but through AT&T operand order and x86_64 addressing.

Important symbols/configuration:
- `RUN:` is simpler: `llvm-mc -triple x86_64 --show-encoding %s | FileCheck %s`.
- Instruction families mirror the Intel-syntax file: `vdpphps`, the `vpdp*` INT8/INT16 families, and `vmpsadbw`.
- The test emphasizes AT&T syntax conventions:
  - Source-before-destination operand order
  - `%` register prefixes
  - immediates with `$`
  - memory operands like `291(%r8,%rax,4)` and RIP-relative broadcasts `(%rip){1toN}`
- Uses high-numbered registers (`%xmm24`, `%zmm24`, `%r14`, `%r8`) to exercise EVEX register extension bits.

Dependencies/integration role:
- Covers AT&T parser/printer plus x86_64 EVEX/VEX encoding in LLVM MC.
- Complements the Intel-syntax/i386 file by proving the same opcodes survive a different frontend syntax and 64-bit addressing/register-extension path.

Risks:
- Operand-order mistakes are a common hazard in AT&T tests; these checks are sensitive to parser/frontend regressions rather than just encoder regressions.
- High-register and RIP-relative cases are important because they stress EVEX prefix fields and 64-bit addressing simultaneously.
- As with the Intel version, the repetition makes maintenance error-prone.

Study notes:
- The test is best read in families: register-only matrix, then memory/broadcast matrix for `xmm`, `ymm`, `zmm`.
- Compare this file with the 32-bit Intel version to separate syntax differences from true encoding-mode differences.
- `vmpsadbw` shows immediate placement in AT&T form: `$imm, src2, src1, dst`.

## `sources/llvm-project/llvm/test/MC/X86/avx10_2satcvtds-32-att.s`
Purpose: 32-bit AT&T-syntax MC encoding test for AVX10.2 saturating/truncating FP-to-int conversion instructions, both scalar and packed. It checks exact bytes for scalar `sd/ss` conversions and packed `pd/ps` to signed/unsigned integer vector conversions.

Important symbols/configuration:
- `RUN:` invokes `llvm-mc -triple i386 --show-encoding`.
- Scalar families:
  - `vcvttsd2sis`, `vcvttsd2usis`
  - `vcvttss2sis`, `vcvttss2usis`
  - SAE-covered register forms and multiple 32-bit memory addressing cases
- Packed families:
  - `vcvttpd2dqs/qqs/udqs/uqqs`
  - `vcvttps2dqs/qqs/udqs/uqqs`
- Width-specific destination behavior is explicit:
  - `pd`/`ps` sources feed `xmm/ymm/zmm` destinations depending on element/result width
  - broadcasts like `{1to2}`, `{1to4}`, `{1to8}`, `{1to16}` reflect source element size and destination vector width
- Some mnemonic suffix variants in memory forms (`...x`, `...y`) distinguish narrower/wider memory-source forms for the same base conversion family.

Dependencies/integration role:
- Exercises X86 MC parsing and EVEX encoding for AVX10.2 sat-convert instructions in AT&T syntax and 32-bit mode.
- Important for feature work around signed/unsigned saturation, truncation semantics, SAE acceptance, and broadcast/compressed-displacement encodings.

Risks:
- This is the densest file in the subset; mnemonic families differ by a single letter, so copy/paste drift is a real maintenance risk.
- SAE legality is instruction-shape dependent; incorrect acceptance/rejection could slip through if only encoding strings are updated mechanically.
- Suffix distinctions such as `...x`/`...y` are easy to misread without nearby instruction definitions.

Study notes:
- The file naturally splits into scalar scalar-destination tests first, then packed destination matrices.
- Signed vs unsigned conversions are usually opcode-adjacent (`0x6d` vs `0x6c` patterns recur).
- Broadcast counts track the number of destination lanes generated from a scalar memory element; that is a good way to reason about why `{1to2}` vs `{1to16}` appears.
