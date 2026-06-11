## `sources/llvm-project/llvm/test/MC/Mips/r5900-invalid.s`
Negative MC test for the `r5900` CPU profile: it deliberately assembles unsupported MIPS III/FP instructions and checks they all fail with the generic “CPU feature not currently enabled” diagnostic. Important coverage is 64-bit mul/div (`dmult*`, `ddiv*`), LL/SC atomics, COP3 loads/stores, most FP compares, FP rounding ops, and all double-precision FP ops; the study point is that R5900 support is modeled as feature masking rather than custom diagnostics, so regressions would likely show up as accidental feature enablement.

## `sources/llvm-project/llvm/test/MC/Mips/reloc-directive-bad-obj.s`
Object-emission failure test for `.reloc` when the offset expression is a symbol (`foo`, `bar`) instead of a section-relative location. It depends on `llvm-mc -filetype=obj` enforcing stricter relocation-offset rules than plain assembly printing; risk area is accepting symbol-relative offsets and emitting malformed reloc records.

## `sources/llvm-project/llvm/test/MC/Mips/reloc-directive-bad.s`
Parser/semantic negative test for `.reloc`. It checks two failure modes: a non-relocatable expression in the target (`.text+.text`) and using a numeric relocation code where a relocation name is required; this guards directive syntax and expression classification before object writing.

## `sources/llvm-project/llvm/test/MC/Mips/reloc-directive-label-offset.s`
Covers `.reloc` offsets expressed through local numeric labels (`1b`, `1f`, `2f`, `3f`) across O32/N32/N64. Important symbols are the temporary labels printed as `$tmpN`/`.LtmpN`, and the expected relocation-table ordering/addend differences per ABI; integration-wise this checks that label-based offsets normalize correctly into reloc entries, with N64 using triplet relocation encodings.

## `sources/llvm-project/llvm/test/MC/Mips/reloc-directive.s`
Broad positive test for MIPS `.reloc` directive support across many relocation names, BFD aliases, and ABIs. It validates both printed assembly form and emitted section/relocation contents, especially addend handling differences between REL-style O32 and explicit-addend N32/N64; the main risk is that adding a relocation kind can break serialization, ordering, or symbol/addend formatting for one ABI only.

## `sources/llvm-project/llvm/test/MC/Mips/relocation-n64.s`
Focused N64 relocation test for composite relocations generated from `%hi/%lo(%neg(%gp_rel(...)))`, including microMIPS variants and a PC-relative `.quad` expression. Important symbols are `foo` in `.text` and `bar` in `.data`; the key study note is that N64 emits relocation triplets such as `R_MIPS_GPREL16/R_MIPS_SUB/R_MIPS_HI16`, so backend bugs here are usually composition/order bugs rather than encoding bugs.

## `sources/llvm-project/llvm/test/MC/Mips/relocation-xfail.s`
Known-failing regression test for microMIPS addend semantics when a symbol like `baz` aliases microMIPS code and therefore needs the ISA-mode bit reflected in the addend (`0x9`, not `0x8`). It documents an unresolved integration issue between symbol-table equivalence and relocation addend encoding for `%got/%lo` and `.gpword`.

## `sources/llvm-project/llvm/test/MC/Mips/relocation.s`
Large relocation matrix for 32-bit MIPS plus a microMIPS text section. It exercises fixup selection, endian-dependent encodings, object relocations, TLS forms, GOT/CALL/Page/Ofst variants, R6 PC-relative relocations, and mixed text/data/local/external symbols (`foo`, `bar`, `foo_mm`, `long_mm`); this is effectively a specification test for MC-layer MIPS relocation lowering, with explicit FIXME/placeholder comments marking unsupported or undocumented cases.

## `sources/llvm-project/llvm/test/MC/Mips/rotations32-bad.s`
Negative test ensuring 64-bit rotate pseudos (`drol`, `dror`) are rejected for 32-bit CPUs from `mips32` through `mips32r6`. It confirms feature gating across both register and immediate forms, so it protects against the assembler accidentally accepting 64-bit aliases on 32-bit targets.

## `sources/llvm-project/llvm/test/MC/Mips/rotations32.s`
Positive test for 32-bit rotate pseudos `rol`/`ror` on pre-R2 and R2+ CPUs. The important behavior is alias expansion: older ISAs expand into `negu`/shift/or sequences, while R2+ can use `rotr`/`rotrv`; study note is that pseudo lowering differs by ISA level even when the source mnemonic is identical.

## `sources/llvm-project/llvm/test/MC/Mips/rotations64.s`
64-bit counterpart to the rotation tests, covering both 32-bit-width rotates and 64-bit-width `drol`/`dror` with many immediates, including wraparound cases like `64`, `65`, `95`, `127`. It validates how immediate normalization maps to `dsll/dsrl/dsll32/dsrl32` sequences or to `drotr/drotr32` on R2+; risks are off-by-one errors in rotate amount folding and wrong choice between `drotr` and `drotr32`.

## `sources/llvm-project/llvm/test/MC/Mips/sc-expansion.s`
Tests how `sc` expands across ISA/ABI combinations, especially for MIPS32/64 R6 where out-of-range offsets must be legalized into address materialization plus `sc 0($tmp)`. Important configuration is the split among classic encodings, `addiu`/`daddiu` helpers, and full constant synthesis for large displacements or symbols; this is a pseudo-expansion correctness test with relocation expectations embedded in objdump output.

## `sources/llvm-project/llvm/test/MC/Mips/scd-expansion.s`
Same idea as `sc-expansion.s`, but for 64-bit `scd` on MIPS64 and MIPS64R6 only. It focuses on large signed and unsigned offsets, symbol-address materialization, and PIC GOT-displacement cases; the primary integration role is protecting the address-lowering path for 64-bit atomic store-conditional pseudos.

## `sources/llvm-project/llvm/test/MC/Mips/section-size.s`
Tests `-mips-round-section-sizes` behavior by creating sections with varying alignment and contents, then checking final ELF section size and alignment. Important distinction is among executable (`"ax"`), alloc-only (`"a"`), and no-flags sections, including an extreme `.p2align 16`; the study point is that section size rounding is target policy, not just generic ELF padding.

## `sources/llvm-project/llvm/test/MC/Mips/set-arch.s`
Checks `.set arch=...` syntax for a wide span of ISA names (`mips1`..`mips64r6`, `octeon`, `octeon+`, `r4000`) and validates with one representative instruction per architecture. It exercises dynamic feature switching inside one file; risk is stale ISA-name mapping or failure to restore the correct feature set when moving between related variants.

## `sources/llvm-project/llvm/test/MC/Mips/set-at-directive-explicit-at.s`
Validates the documented `.set at=$reg` syntax and the warning behavior when `$at` is used without `.set noat`. Important cases are explicit `$1`, `$at`, remapping to other registers, and confirming warnings report the current AT register number; this tests assembler state tracking more than encoding.

## `sources/llvm-project/llvm/test/MC/Mips/set-at-directive.s`
Exhaustive positive test that `.set at=$reg` remaps macro-expansion scratch register selection for a large-offset `lw`. Each block checks that the synthesized `lui/addu/lw` sequence uses the configured AT register, including aliases like `$a0`, `$gp`, `$sp`, `$ra`; integration-wise this protects macro expander dependence on assembler environment state.

## `sources/llvm-project/llvm/test/MC/Mips/set-at-noat-bad-syntax.s`
Parser negative test for malformed `.set at` / `.set noat` directives. It covers missing `=`, missing register, bad `$` forms, invalid register names/numbers, and trailing junk; this is pure directive grammar hardening.

## `sources/llvm-project/llvm/test/MC/Mips/set-defined-symbol.s`
Tests `.set` assigning symbols to other symbols/locations and how that affects emitted symbol names in disassembly. Important symbols are `foo`, `bar`, `a`, `b`, and `dot`; the visible behavior shows aliasing/retargeting of global and weak symbols, with risk centered on symbol-table identity and label naming rather than encoding.

## `sources/llvm-project/llvm/test/MC/Mips/set-mips-directives-bad.s`
Negative counterpart for `.set mips*` ISA directives under a baseline `-mcpu=mips1`. Each subsequent `.set` enables parsing of the directive itself but not unsupported instruction features relative to the active target, so instructions like `ll`, `dadd`, `rotr`, `mod`, `drotr32` must fail; this guards against `.set` over-permissively bypassing feature checks.

## `sources/llvm-project/llvm/test/MC/Mips/set-mips-directives.s`
Positive version of ISA-mode switching with `.set mips1` through `.set mips64r6`. It demonstrates that the directive stream updates accepted instruction set incrementally and that emitted printed assembly reflects normalized syntax; study note: `mips32r3/r5` here matter mostly as aliases that inherit `rotr` capability.

## `sources/llvm-project/llvm/test/MC/Mips/set-mips0-directive.s`
Tests `.set mips0` as “restore command-line/default ISA” after temporarily switching to other modes. The file proves that after changing to `mips32r6` or `mips3`, `.set mips0` re-enables the original `mips32r2` feature set so `rotr` remains valid but `mod`/`dadd` do not persist implicitly.

## `sources/llvm-project/llvm/test/MC/Mips/set-mips16-directive.s`
Minimal acceptance test for `.set mips16` / `.set nomips16`. It does not validate codegen, only that the directives round-trip through the integrated assembler without syntax failure; the FIXME notes backend maturity is still limited.

## `sources/llvm-project/llvm/test/MC/Mips/set-nodsp.s`
Checks runtime feature toggling of DSP ASEs with `.set nodsp`, `.set dsp`, and `.set dspr2`. Representative instructions are `lbux` and `append`; the key risk is incorrect interaction between command-line `+dspr2` and local directive-based enable/disable state.

## `sources/llvm-project/llvm/test/MC/Mips/set-nomacro-micromips.s`
Ensures `.set nomacro` in microMIPS mode suppresses warnings only when an instruction truly expands into multiple instructions, and does not mis-warn for branches, `lwm/swm`, or plain `add` under the tested cases. Integration role is warning-policy validation rather than expansion correctness.

## `sources/llvm-project/llvm/test/MC/Mips/set-nomacro.s`
Comprehensive warning-policy test for `.set nomacro` in regular MIPS mode. It enumerates many pseudos (`li`, `la`, branch aliases, unaligned loads, PIC `jal`, etc.) and checks exactly which uses expand to multiple instructions; the study value is as a catalog of macro-expansion boundaries in the assembler.

## `sources/llvm-project/llvm/test/MC/Mips/set-oddspreg-nooddspreg-error.s`
Negative test for odd single-precision FPU register policy with `-mattr=+nooddspreg`. It shows `.set oddspreg` can temporarily override the restriction, but `.set nooddspreg` restores diagnostics; risk area is incorrect precedence between target attributes and local state.

## `sources/llvm-project/llvm/test/MC/Mips/set-oddspreg-nooddspreg.s`
Positive counterpart showing `.set oddspreg` and `.set nooddspreg` directives are accepted and printed under a target initially built with `+nooddspreg`. It is mostly a state-roundtrip test.

## `sources/llvm-project/llvm/test/MC/Mips/set-push-pop-directives-bad.s`
Negative test for environment stack management with `.set push` / `.set pop`. It covers underflow, trailing-token syntax errors, and semantic restoration of feature state (`softfloat` nested under `hardfloat`); the main risk is environment-stack corruption affecting later parsing.

## `sources/llvm-project/llvm/test/MC/Mips/set-push-pop-directives.s`
Positive environment-stack test: `.set push` snapshots AT register choice, reorder state, ASE features (`msa`), and ISA selection, then `.set pop` restores them. Representative instructions (`lw`, `b`, `addvi.b`, `mod`, `lbux`) prove state restoration affects macro expansion, delay-slot insertion, and feature gating together.

## `sources/llvm-project/llvm/test/MC/Mips/set-softfloat-hardfloat-bad.s`
Negative test for toggling floating-point availability under a target started with `+soft-float`. `.set hardfloat` temporarily permits FP arithmetic, while `.set softfloat` must re-disable it; this guards local override logic for FP feature bits.

## `sources/llvm-project/llvm/test/MC/Mips/set-softfloat-hardfloat.s`
Simple positive round-trip for `.set hardfloat` / `.set softfloat` under an initially soft-float target. It verifies the assembler honors the temporary override for FP arithmetic and then prints the directives back.

## `sources/llvm-project/llvm/test/MC/Mips/set-sym-recursive.s`
Split-file test for recursive `.set` symbol definitions. `1.s` expects a cyclic-dependency error on `A` plus a later “expected relocatable expression” when emitting `.word A`; `2.s` checks `B` emits both cycle detection and unevaluable-expression diagnostics. This is about symbol-evaluation graph handling, not encoding.

## `sources/llvm-project/llvm/test/MC/Mips/sort-relocation-table.s`
Specification-heavy test for MIPS relocation-table sorting rules, especially pairing/ordering of `R_MIPS_HI16` with `R_MIPS_LO16` and `R_MIPS_GOT16` with `R_MIPS_LO16` on local symbols. Each synthetic section encodes one matching-orphaning scenario; integration role is in `MipsELFObjectWriter` relocation post-processing, with high risk because incorrect order can silently mislink.

## `sources/llvm-project/llvm/test/MC/Mips/sym-expr.s`
Parser test for symbol expressions in instruction operands, specifically `jal` targets like `__start + 0x4` and parenthesized negatives. It checks normalized operand printing (`Imm<__start-16>`), so the concern is expression folding/canonicalization in the assembler parser.

## `sources/llvm-project/llvm/test/MC/Mips/target-soft-float.s`
Large negative feature-gating test for soft-float targets across `mips32`, `mips64`, `mips32r2`, and `mips32r6`. It enumerates classic FP arithmetic, FP loads/stores/moves, R2-only FP ops, and R6 compare/select/class instructions to ensure all are rejected when FPU features are disabled; this is broad regression coverage for target-feature plumbing.

## `sources/llvm-project/llvm/test/MC/Mips/tls-symbols.s`
Ensures use of TLS relocation variants (`%tlsgd`, `%dtprel_*`, `%tprel_*`, `%gottprel`) marks undefined symbols as TLS symbols in the ELF symbol table. Important symbols `foo1`..`foo6` are all `.hidden`; integration-wise this protects semantic tagging derived from relocation kind rather than declaration syntax.

## `sources/llvm-project/llvm/test/MC/Mips/unaligned-nops.s`
Tiny object-generation smoke test for alignment after an initial single byte followed by `.p2align 2` and a label. Its purpose is likely to ensure alignment padding/nop insertion in MIPS object emission does not mis-handle unaligned starts; there are no explicit checks, so it mainly guards against crashes/assertions.

## `sources/llvm-project/llvm/test/MC/Mips/unsupported-relocation.s`
Negative test that `.byte x` and `.byte x+1` fail cleanly with “MIPS does not support one byte relocations” instead of crashing. It targets unsupported relocation width detection in object emission.

## `sources/llvm-project/llvm/test/MC/Mips/update-module-level-options.s`
Tests interaction between module-level options and later `.set` changes for odd FPU register policy. Starting from `-mattr=+fp64,-nooddspreg`, `.module nooddspreg` forbids `$f1`, `.set oddspreg` temporarily allows it, and `.set mips0` restores module-level restrictions; key study point is that `.set mips0` restores module state, not just command-line ISA.

## `sources/llvm-project/llvm/test/MC/Mips/user-macro-argument-separation.s`
Parser test for user-defined macro argument separation when arguments are whitespace-delimited rather than comma-delimited, including unary `~`, binary `+`, and parentheses. The macro `EX2` deliberately swaps argument roles, making this a targeted test of expression tokenization and macro argument boundaries.

## `sources/llvm-project/llvm/test/MC/Mips/virt/invalid.s`
Negative parser/validator test for MIPS virtualization ASE instructions on 32-bit and microMIPS targets with `+virt`. It exhaustively checks operand count/type/range errors for `mfgc0/mtgc0/mfhgc0/mthgc0`, `hypcall`, and TLB guest ops like `tlbginv`; this file is effectively the operand contract for the VZ instruction set.

## `sources/llvm-project/llvm/test/MC/Mips/virt/invalid64.s`
64-bit virtualization negative test for `dmfgc0` and `dmtgc0`. It mirrors the operand/range coverage of the 32-bit file and guards the 64-bit-specific instruction forms.

## `sources/llvm-project/llvm/test/MC/Mips/virt/module-novirt.s`
Checks `.module novirt` clears the VZ ASE flag in emitted `MIPS.abiflags` even when the command line enabled `+virt`. It is an object-metadata test: the source body is trivial, but the real dependency is ABI-flags emission.

## `sources/llvm-project/llvm/test/MC/Mips/virt/module-virt.s`
Complementary test showing `.module virt` causes the VZ ASE flag to be present in `MIPS.abiflags`, and allows a `hypcall` instruction. This ties assembly-level feature directives to ELF ABI metadata.

## `sources/llvm-project/llvm/test/MC/Mips/virt/set-novirt-directive.s`
Negative test that `.set novirt` disables virtualization instructions mid-file even if the target started with `+virt`. It specifically checks `hypcall` is feature-gated after the directive.

## `sources/llvm-project/llvm/test/MC/Mips/virt/set-virt-directive.s`
Positive counterpart showing `.set virt` enables virtualization instructions on CPUs that support the ASE but did not start with it enabled. The visible encoding check for `hypcall` confirms this is a real feature toggle, not just syntax acceptance.

## `sources/llvm-project/llvm/test/MC/Mips/virt/valid-micromips.s`
Positive encoding test for VZ instructions in microMIPS mode. It covers defaulted selector operands, immediate forms, and no-operand guest TLB ops; the main integration role is confirming the microMIPS encoder and operand normalizer agree with the regular MIPS forms.

## `sources/llvm-project/llvm/test/MC/Mips/virt/valid.s`
Positive encoding test for regular MIPS VZ instructions. Important symbols are the instruction mnemonics themselves and their optional selector/immediate fields; risks are wrong default selector encoding or confusion between `mfgc0`/`mtgc0` and high-half variants.

## `sources/llvm-project/llvm/test/MC/Mips/virt/valid64.s`
Positive encoding test for 64-bit guest coprocessor transfer instructions `dmfgc0` and `dmtgc0`. It exists to keep the 64-bit encoder path covered separately from 32-bit `mfgc0/mtgc0`.

## `sources/llvm-project/llvm/test/MC/Mips/xgot.s`
Realistic xgot-mode function body compiled to assembly, used to verify emitted relocations like `R_MIPS_GOT_HI16/LO16` and `R_MIPS_CALL_HI16/LO16`. Important symbols are `_gp_disp`, `ext_1`, `printf`, and `$.str`; integration-wise this checks MC relocation lowering for large-GOT sequences generated by frontends/codegen, not just hand-written minimal forms.

## `sources/llvm-project/llvm/test/MC/PowerPC/aix-file-symbols-empty.s`
AIX/XCOFF symbol-table test ensuring that when no `.file` directive is present, the emitted C_FILE debug symbol uses the literal name `.file`. It also checks surrounding function-like global symbols `.var1` and `.var2`; this is object-metadata behavior specific to XCOFF.

## `sources/llvm-project/llvm/test/MC/PowerPC/aix-file-symbols.s`
Checks that multiple `.file` directives on AIX/XCOFF emit multiple C_FILE/XFT_FN symbols (`1.c`, `2.c`, `3.c`). The role is to validate source-file symbol emission, not instruction encoding.

## `sources/llvm-project/llvm/test/MC/PowerPC/case-insensitive-regs.s`
Small parser acceptance test showing uppercase `%R1/%R3` register spellings are accepted and normalized in printed assembly. It guards register-name case folding.

## `sources/llvm-project/llvm/test/MC/PowerPC/cfi-register-directive-parse.s`
Tests that `.cfi_register` accepts registers with `%` prefixes in operand syntax, matching ordinary instruction parsing. Important symbols are `lr` and `%r12`; integration role is in the assembler’s CFI directive parser rather than backend codegen.

## `sources/llvm-project/llvm/test/MC/PowerPC/dcbt.s`
Checks operand-order aliasing for `dcbt`/`dcbtst`: server-style default syntax vs `-mcpu=a2` embedded-style syntax. Same encodings must be reached from different textual operand orders, so this is a parser/pretty-printer compatibility test.

## `sources/llvm-project/llvm/test/MC/PowerPC/deprecated-p7.s`
Verifies `mftb` prints as canonical `mfspr 3, 268` on newer Power targets without a deprecation warning, while older `601` still accepts `mftb` directly. It documents mnemonic canonicalization differences by CPU generation.

## `sources/llvm-project/llvm/test/MC/PowerPC/directive-parse-err.s`
Error-counting parser test for several PowerPC directives: `.word`, `.llong`, `.tc`, `.machine`, `.abiversion`, and `.localentry`. It is carefully structured to ensure exactly one error per bad line and no false positives from end-of-line comments, so it protects directive parser recovery behavior.

## `sources/llvm-project/llvm/test/MC/PowerPC/dollarpc.s`
Encoding test for branch expressions using `$` as the current location (`bdnz $-8`). It checks endian-sensitive encoding only; study note is that PPC branch-expression parsing recognizes `$` as PC-like shorthand.

## `sources/llvm-project/llvm/test/MC/PowerPC/fixup-out-of-range.s`
Negative fixup-range test for 14-bit and 24-bit branch relocations, both relative and absolute spellings. It checks out-of-range high/low cases and misalignment diagnostics; this is important because branch fixup validation sits between parser and object emission and can silently mis-encode if wrong.

## `sources/llvm-project/llvm/test/MC/PowerPC/gnu-attribute.s`
Simple round-trip test for `.gnu_attribute 4, 13` on 64-bit big- and little-endian PPC Linux triples. It validates assembler acceptance and printing, not ELF inspection.

## `sources/llvm-project/llvm/test/MC/PowerPC/htm.s`
Positive encoding test for hardware transactional memory instructions (`tbegin`, `tend`, `tabort*`, `tsuspend`/`tresume`, `tcheck`, `treclaim`, `trechkpt`). It covers aliases like `tsr. 0/1` and checks both endiannesses; risk is mnemonic alias parsing versus raw opcode selection.

## `sources/llvm-project/llvm/test/MC/PowerPC/invalid-instructions-spellcheck.s`
Tests mnemonic spell-check suggestions for invalid instructions. It covers no suggestion for very distant strings, single suggestion (`vmaxfpg` -> `vmaxfp`), multi-suggestion lists, and missing-instruction syntax; this is parser UX logic rather than target semantics.

## `sources/llvm-project/llvm/test/MC/PowerPC/lcomm.s`
Object layout test for `.lcomm foo, 16, 16` on PPC ELF. It checks `.bss` section type/flags/size/alignment, so the file is about assembler data directive lowering into ELF common storage.

## `sources/llvm-project/llvm/test/MC/PowerPC/lit.local.cfg`
Local lit config that disables the PowerPC MC tests when the build lacks the `PowerPC` target. It is a harness-level dependency gate, not codegen logic.

## `sources/llvm-project/llvm/test/MC/PowerPC/modern-aix-as.s`
Feature-gating test for instructions only accepted with `+modern-aix-as`, on both ELF-like and XCOFF-like PPC targets. Important mnemonics are `mtudscr`, `mfudscr`, and `xxspltd`; the study point is that acceptance is keyed off an assembler-mode feature, not purely architecture.

## `sources/llvm-project/llvm/test/MC/PowerPC/pcrel-tls-general-dynamic-address-load-reloc.s`
Relocation test for PPC64 PC-relative TLS general-dynamic addressing with `paddi ... @got@tlsgd@pcrel` and `bl __tls_get_addr@notoc(x@tlsgd)`. It validates the pair `R_PPC64_GOT_TLSGD_PCREL34` plus `R_PPC64_TLSGD` and the call relocation `R_PPC64_REL24_NOTOC`; integration role is new PC-relative TLS syntax lowering.

## `sources/llvm-project/llvm/test/MC/PowerPC/pcrel-tls-general-dynamic-value-load-reloc.s`
Same relocation shape as the previous file, but with a value load (`lwz 3, 0(3)`) after `__tls_get_addr`. The purpose is to prove the relocation lowering is identical regardless of whether the resolved TLS pointer is used as an address or dereferenced immediately.

## `sources/llvm-project/llvm/test/MC/PowerPC/pcrel-tls-initial-exec-address-load-reloc.s`
Tests initial-exec PC-relative TLS sequence using `pld ... @got@tprel@pcrel` followed by `add ... x@tls@pcrel`. Important emitted relocations are `R_PPC64_GOT_TPREL_PCREL34` and `R_PPC64_TLS`; note the TLS relocation applies at a byte-displaced field inside the instruction.

## `sources/llvm-project/llvm/test/MC/PowerPC/pcrel-tls-initial-exec-value-load-reloc.s`
Same initial-exec relocation coverage, but the second instruction is `lwzx` instead of address arithmetic. It guards the indexed-load parser and relocation attachment path for `x@tls@pcrel`.

## `sources/llvm-project/llvm/test/MC/PowerPC/pcrel-tls-local-dynamic-reloc.s`
Tests local-dynamic PC-relative TLS lowering, both address-load and value-load forms. It combines `@got@tlsld@pcrel`, `__tls_get_addr@notoc(x@tlsld)`, and `x@DTPREL`, expecting `R_PPC64_GOT_TLSLD_PCREL34`, `R_PPC64_TLSLD`, `R_PPC64_REL24_NOTOC`, and `R_PPC64_DTPREL34`; this is a high-value integration test for multi-relocation TLS sequences.

## `sources/llvm-project/llvm/test/MC/PowerPC/pcrel-tls-local-exec-address-load-reloc.s`
Minimal local-exec PC-relative TLS test using `paddi 3, 13, x@TPREL, 0`. It ensures `x@TPREL` lowers to `R_PPC64_TPREL34`.

## `sources/llvm-project/llvm/test/MC/PowerPC/pcrel-tls-local-exec-value-load-reloc.s`
Value-load variant of the local-exec test: `paddi` followed by `lwz 3, 0(3)`. It exists to ensure no special-case regression when the computed TPREL address is immediately dereferenced.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc-encoding-ISAFuture.s`
Very large positive encoding test for future/experimental PPC ISA instructions, spanning MMU/TLB ops, matrix/crypto/AI/vector ops, and new prefixed immediates. It is primarily an encoder specification dump across big- and little-endian modes; risk is high because many instructions use new prefixed forms or dense bitfield operands, so this file serves as broad opcode coverage.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc-llong.s`
Data directive test for `.llong 0`, verifying an 8-byte `.data` section with zero contents on PPC 32/64 BE/LE. It checks section size and raw bytes, so it is about assembler data-size semantics.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc-machine.s`
Acceptance smoke test for `.machine` directive variants such as `push/pop`, quoted forms, `ppc64`, `altivec`, `power4`, `power8`. It currently only asserts syntax acceptance, which makes it useful as a parser compatibility test with toolchains like glibc.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc-nop.s`
Object-data test for alignment padding on PPC. After `blr`, `.p2align 3` should insert a canonical PPC nop (`0x60000000`), while alignment after a raw `.byte 0x42` should use zero padding; this guards target-specific nop-filling policy.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc-reloc.s`
Simple relocation emission test for PPC ELF function calls. It checks `bl printf@plt` becomes `R_PPC_PLTREL24` and `_GLOBAL_OFFSET_TABLE_@local-4` becomes `R_PPC_LOCAL24PC` with addend `-4`; integration role is validating common call/GOT relocation lowering.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc-word.s`
Data directive size test showing `.word 0` produces a 2-byte object on PPC in this assembler dialect. The key study note is that PPC MC here treats `.word` as 16-bit, unlike many other assemblers where it is 32-bit, so this file documents a target-specific directive semantic.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc32-R_PPC_DTPREL32-reloc.s`
Checks DWARF/debug-section emission of `@DTPREL` relocation with an added bias (`+32768`) on 32-bit PPC. It expects `R_PPC_DTPREL32` in `.rela.debug_info`, showing that TLS relocation lowering is not limited to code/data sections.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc32-ba.s`
Positive encoding test that absolute branch `ba` accepts large and negative immediates in 32-bit mode. It mostly validates range/sign handling in parser plus encoder for absolute 24-bit branch targets.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc32-extpid-e500.s`
Encoding test for e500/e500mc-specific extended PID instructions like `lbepx`, `stwepx`, `dcbtep`, `icbiep`, and related SPR/cache ops. This is targeted embedded-core opcode coverage.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc32-reloc-directive.s`
PowerPC analogue of the MIPS `.reloc` tests: it checks printing and emitted relocations for `R_PPC_NONE`, `R_PPC_ADDR32`, `R_PPC_REL16_HI`, `R_PPC_REL16_HA`, and BFD aliases. Important study point is that integer addends print as `- 0x...` targets in readobj output, while symbol-based relocations retain symbol/addend separation.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc32-tls.s`
Parser and relocation test for 32-bit PPC TLS call syntax around `__tls_get_addr`, covering `@tlsgd`, `@tlsld`, `@plt`, addends, and a few intentionally odd but accepted spellings. It also includes negative parsing cases under `ERR`; this is effectively the grammar and relocation contract for PPC32 TLS call expressions.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-abiversion.s`
Minimal object-header test that `.abiversion 2` sets ELF header flags accordingly on PPC64 BE/LE and is accepted for null output. It is metadata-only.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-abs-reloc.s`
Tests low-part relocation/immediate folding for large absolute differences like `(lab2-test)@l` and raw constant `8389632@l` in load instructions (`lxv`, `ld`, `lwz`). The goal is to ensure low-16 extraction/folding yields the expected signed displacement without spurious reloc issues.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-dq-expr.s`
Disassembly/relocation test for DS/DQ-style TOC expressions in PPC64 ELFv2-like code, especially `vecA@toc@l` consumed by `lxv` and `vecB@toc@l` by `stxv`. Important symbols are `.TOC.`, `vecA`, `vecB`, and `.localentry`; this guards correct choice of `R_PPC64_TOC16_LO_DS` for vector memory ops.

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-encoding-4xx.s`
Large encoding test for PowerPC 4xx-specific instructions, including DCR access, TLB read/write aliases, cache-control ops, SPR moves, and branch-register family instructions. It mainly protects alias parsing (`tlbre`, `tlbwe`, `dci`, `ici`) and embedded-core opcode emission.


