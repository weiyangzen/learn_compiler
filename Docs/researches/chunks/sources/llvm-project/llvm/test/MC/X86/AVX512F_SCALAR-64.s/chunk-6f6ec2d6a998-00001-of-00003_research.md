## `sources/llvm-project/llvm/test/MC/X86/AVX512F_SCALAR-64.s`

**Purpose:** LLVM MC regression test for x86-64 AVX512F scalar instruction assembly encodings. The `RUN` line assembles with `llvm-mc -triple x86_64-unknown-unknown -mcpu=skx --show-encoding` and validates printed mnemonics plus exact byte encodings using `FileCheck`.

**Important content:** The visible chunk covers many scalar FP instruction families in AT&T syntax: `vaddsd/ss`, `vcmpeqsd/ss`, `vcomisd/ss`, signed/unsigned scalar convert forms, truncating convert forms, `vdivsd/ss`, `vfixupimmsd/ss`, and FMA/FMSUB variants such as `vfmadd132/213/231*` and `vfmsub132/213/231*`. It systematically checks register forms, memory forms, absolute displacement `485498096`, indexed addressing, positive/negative displacements, `%xmm1` versus `%xmm15`, `%r13d/%r15`, `%k2` masks, `{z}`, `{sae}`, and rounding controls `{rn-sae}`, `{rd-sae}`, `{ru-sae}`, `{rz-sae}`.

**Dependencies/configuration:** Depends on LLVM test tools `llvm-mc` and `FileCheck`, x86 target support, and an `skx` CPU feature set. The exact encodings exercise VEX and EVEX prefix selection, mask bits, EVEX zeroing, EVEX rounding/SAE fields, immediate bytes, ModRM/SIB addressing, and compressed displacement behavior.

**Integration role:** This is a backend assembler/MC encoding contract test. It protects X86 instruction definitions, parser handling of AVX512 modifiers, EVEX/VEX encoding selection, and printed assembly normalization from regressions.

**Risks:** The file is highly repetitive and likely generated, so copy/paste or generator bugs can silently duplicate bad expectations. Exact byte checks are intentionally brittle: any valid encoding policy change must update many lines. The visible chunk ends mid-`vfmsub231ss` check, so completeness and final syntax cannot be assessed from this partial view. A visible `{evex} {evex} vcvtss2si` line may be intentional coverage or a generator artifact; this chunk alone does not establish which.

**Study notes:** Read each block as a matrix over operand width (`sd` 64-bit FP vs `ss` 32-bit FP), operand location, high/low registers, and AVX512 modifiers. The displacement choices are meaningful: `512` for double and `256` for single commonly expose compressed displacement scaling, while negative forms verify signed disp8 boundaries.
