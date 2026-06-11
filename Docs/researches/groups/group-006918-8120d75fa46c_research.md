## `sources/llvm-project/llvm/test/MC/MachO/AArch64/emit-dwarf-unwind.s`
Purpose: regression test for Mach-O unwind selection on Darwin, checking when LLVM emits compact unwind only vs DWARF FDEs. Important symbols are `_main` and `_foo`; `_foo` uses `.cfi_escape 0x2e, 0x10` to force `DW_CFA_GNU_args_size`, which compact unwind cannot represent. Dependencies are `llvm-mc`, `llvm-objdump --dwarf=frames`, and `FileCheck`; study note: this is really testing policy around `--emit-dwarf-unwind` and unsupported CFI opcodes, with risk of regressions when unwind lowering changes.

## `sources/llvm-project/llvm/test/MC/MachO/AArch64/ld64-workaround.s`
Purpose: verifies LLVM no longer applies an old arm64 Darwin relocation workaround for pre-2015 `ld64`, and now emits normal local unsigned relocations. Symbols/sections `Lcfstring`, `Llit4`, `Llit8`, `Llit16` are referenced from `__DATA,__data` and are expected to produce `ARM64_RELOC_UNSIGNED` entries against either a symbol or a section. Integration role: anchors current Mach-O relocation behavior to match x86-64-style expectations; risk is accidental reintroduction of historical compatibility hacks.

## `sources/llvm-project/llvm/test/MC/MachO/AArch64/lit.local.cfg`
Purpose: target gate for the AArch64 Mach-O MC test directory. It marks the directory unsupported unless `AArch64` is present in `config.root.targets`. Integration role is purely Lit configuration; risk is low, but missing/renamed target strings would silently skip coverage.

## `sources/llvm-project/llvm/test/MC/MachO/AArch64/mergeable.s`
Purpose: checks symbol-vs-section relocation choice for references into mergeable sections. `L0` in `__literal4` and `L1` in `__cstring` are emitted both as plain `S` and `S+K`; the expected rule is that plain symbol address can fold to a section relocation, while symbol-plus-offset stays symbol-based. Study note: this exercises Mach-O atomization semantics around mergeable data, which are easy to break if section classification changes.

## `sources/llvm-project/llvm/test/MC/MachO/AArch64/reloc-crash.s`
Purpose: regression test for a Darwin linker crash workaround in literal pointer sections. `Lbar` in `__TEXT,__cstring` is referenced from `__foo,__bar,literal_pointers`, and the test insists on an external `ARM64_RELOC_UNSIGNED` against symbol `Lbar`. Risk: removing this apparently-redundant external relocation may re-trigger old `ld64` crashes.

## `sources/llvm-project/llvm/test/MC/MachO/AArch64/reloc-crash2.s`
Purpose: crash-only regression coverage for an `@PAGEOFF` relocation referencing `L_bar` in another section. The key instruction is `ldr x0, [x8, L_bar@PAGEOFF]`, which must yield `ARM64_RELOC_PAGEOFF12` against symbol `ltmp1`. Integration role: protects the AArch64 Mach-O fixup path from null/invalid symbol handling during pageoff relocation creation.

## `sources/llvm-project/llvm/test/MC/MachO/AArch64/reloc-errors.s`
Purpose: negative test for invalid Mach-O AArch64 relocations. It checks three diagnostics: conditional branch to external symbol, invalid `tbz` relocation, and unsupported `adr` fixup kind. Study note: this file documents assembler-side relocation legality rules, not encoding success paths.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/aliased-symbols.s`
Purpose: symbol table test for ARM Mach-O aliases, including aliases to defined symbols, undefined symbols, and temporary labels. Important cases are `alias_to_early`, `alias_to_late`, `alias_to_local`, `extern_test`, and `var1 = var2`; the checks distinguish resolvable aliases from Mach-O indirect symbols (`N_INDR`). Risk: alias canonicalization changes can easily break symbol kinds, flags, or value resolution.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/bad-darwin-ARM-offset-scattered.s`
Purpose: negative test for oversized scattered relocation offsets on 32-bit ARM Darwin. The large `.space` creates an offset `0x1029EB8`, and `movw r0, :lower16:(fn2-L1)` must fail because Mach-O cannot encode that displacement in the resulting scattered relocation. Study note: this is about object-format limits, not ARM instruction legality.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/bad-darwin-ARM-reloc.s`
Purpose: validates diagnostics for subtraction expressions involving undefined symbols on Darwin ARM. The failing expressions `.word a - b` and `.word c - b` ensure both minuend and subtrahend restrictions are enforced. Integration role: prevents silently emitting nonsense relocations for unresolved section differences.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/bad-darwin-directives.s`
Purpose: ensures ELF/EABI-style ARM directives are rejected under Darwin Mach-O parsing. The file probes `.eabi_attribute`, `.cpu`, `.fpu`, `.arch`, `.fnstart`, `.tlsdescseq`, and `.object_arch`, all expected to diagnose as unknown. Study note: this protects dialect separation between Darwin and non-Darwin ARM assemblers.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/build-version-diagnostics.s`
Purpose: exhaustive parser/diagnostic coverage for `.build_version`. It checks target-mismatch warnings, override warnings, and syntax/range errors for platform names and OS version components, including trailing-token rejection. Risk: parser refactors can easily move caret locations or weaken validation.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/build-version-encode.s`
Purpose: verifies that `.build_version tvos,1,2,3` encodes into `LC_BUILD_VERSION` with platform `tvos` and version `1.2.3`. Dependencies are `llvm-mc` and `llvm-readobj --macho-version-min`. Integration role: basic positive-path encoding test for build-version load commands.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/build-version-sdk-version-errors.c`
Purpose: negative coverage for the optional `sdk_version` clause on `.build_version`. It checks missing commas, non-integer tokens, and out-of-range SDK minor/subminor values. Study note: despite the `.c` suffix, this is assembler input.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/build-version-sdk-version.s`
Purpose: positive parser round-trip for `.build_version ... sdk_version ...` across `macos`, `ios`, `tvos`, `watchos`, and `xros`. The test only checks textual assembly output normalization, not object encoding. Integration role: protects pretty-printing and accepted platform spellings.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/build-version.s`
Purpose: positive parser/pretty-printer test for `.build_version` without SDK clauses. It validates normalization of omitted trailing zeroes and support for multiple Darwin platforms including `xros`. Risk is mostly parser drift.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/compact-unwind-armv7k.s`
Purpose: dense regression suite for ARMv7k compact unwind encoding synthesis from CFI. Important symbols are `_test_*` functions covering GPR saves, VFP saves, varargs-like stack setup, and fallback cases that encode as `0x04000000`. Study note: this is a high-value ABI test because compact unwind encoding must match Apple runtime expectations exactly.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/darwin-ARM-reloc.s`
Purpose: end-to-end object layout test for ARM Mach-O relocations, symbols, sections, and load-command metadata. It exercises `bl` relocations to `_printf` and `_f0`, plus a `SECTDIFF/PAIR` relocation for `Lsc0_0 - Ld0_0`. Integration role: broad ABI conformance test for 32-bit ARM Darwin object emission.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/darwin-Thumb-reloc.s`
Purpose: equivalent broad object-layout test for Thumb Darwin. It checks `ARM_THUMB_RELOC_BR22` for `blx _printf` and an `ARM_RELOC_SECTDIFF` pair for a literal to `L_.str-(LPC0_0+4)`, plus `ThumbDef` symbol flags on `_main`. Risk: Thumb/ARM mode bookkeeping and relocation offsets are common regression points.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/data-in-code.s`
Purpose: verifies Mach-O `DataInCode` table emission from `.data_region`/`.end_data_region`. It covers plain data plus `jt32`, `jt16`, and `jt8` kinds and checks resulting offsets, lengths, and encoded kinds. Integration role: protects metadata used by disassemblers and runtime tooling to distinguish embedded data from instructions.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/directive-type-diagnostics.s`
Purpose: Darwin ARM diagnostic for malformed `.type` syntax. The only check is that `.type symbol 32` produces the expected parser error and caret. Study note: this is generic directive validation under Mach-O, not an ARM encoding test.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/ios-version-min-load-command.s`
Purpose: positive test for `.ios_version_min` encoding into `LC_VERSION_MIN_IPHONEOS`. It checks the load command fields using a deliberately odd but valid version `99.8.7`. Integration role: baseline legacy version-min load-command coverage.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/lit.local.cfg`
Purpose: Lit target gate for ARM Mach-O MC tests. It disables the directory unless `ARM` is present in `config.root.targets`. Risk is only skipped coverage if target naming changes.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/llvm-objdump-macho-stripped.s`
Purpose: checks that `llvm-objdump -d --macho` still disassembles stripped Thumb Mach-O objects with no symbols. The single `nop` is enough to verify raw decoding at offset 0. Integration role: tool-side usability regression coverage.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/llvm-objdump-macho.s`
Purpose: verifies `llvm-objdump` fully disassembles multiple Thumb functions, not just the first symbolized range. `_fib` and `_main` plus a trailing `nop` check symbol boundary handling and sequential decode. Risk: stale symbol/range logic in Mach-O disassembly.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/long-call-branch-island-relocation.s`
Purpose: ensures far Thumb `bl _foo` gets emitted as an external branch relocation so the linker can insert a branch island. The huge `.space 20000000` forces the call out of architectural range. Integration role: this is Darwin-specific long-branch ABI behavior, not mere relaxation.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/no-subsections-reloc.s`
Purpose: proves that without `.subsections_via_symbols`, same-section non-local references can be resolved immediately with no relocations. `_foo` loads from `bar` in the same section, and the check requires `RelocationCount: 0`. Study note: atomization mode directly affects relocation emission on Mach-O.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/nop-armv4-padding.s`
Purpose: verifies `.align 4` padding bytes for ARMv4 Darwin code use the correct no-op encoding. The expected fill is repeated `mov r0, r0` (`E1A00000`). Integration role: instruction-padding policy is architecture-version-sensitive and affects binary stability.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/nop-armv6t2-padding.s`
Purpose: same padding check for ARMv6T2, where `.align` should use the newer architectural NOP encoding (`E320F000`). This distinguishes per-CPU padding selection logic. Risk: generic padding changes can accidentally erase CPU-specific behavior.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/nop-thumb-padding.s`
Purpose: verifies Thumb padding on older ARMv6 Darwin uses `C046` (`mov r8, r8`) rather than Thumb-2 `nop`. It checks the repeated padding pattern around an aligned `adds`. Study note: this is another architecture-version-specific codegen policy test.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/nop-thumb2-padding.s`
Purpose: verifies Thumb-2 Darwin padding uses `00BF` NOPs. Compared with the ARMv6 test, it locks down the upgrade in padding encoding once Thumb-2 is available. Integration role: protects alignment filler selection.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/relax-thumb-ldr-literal.s`
Purpose: checks that `ldr r2, (_foo - 4)` is relaxed to a direct function-relative literal form with no relocation. Important outcome is the exact section bytes `5FF80820` and zero relocations. Risk: expression handling or relaxation changes could reintroduce relocations or misencode offsets.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/relax-thumb2-branches.s`
Purpose: tests conditional branch relaxation between wide and narrow Thumb encodings based on target distance. `ble Lfoo` must become wide over a 258-byte gap, while `ble Lbaz` stays narrow over 256 bytes. Study note: this is pure encoding/relaxation coverage; it does not inspect relocations.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/static-movt-relocs.s`
Purpose: validates relocation pairs for `movw`/`movt` with static symbol-plus-constant expressions in Thumb. `bar + 16` should produce `ARM_RELOC_HALF` plus `ARM_RELOC_PAIR` entries with the expected lengths and symbol references. Integration role: halfword relocation bookkeeping is ABI-sensitive and easy to misorder.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/thumb-bl-jbits.s`
Purpose: regression test for correct Thumb `bl` J1/J2 bit encoding on a large backward branch assembled from a label reference. The huge data gap forces a displacement of `-4441096`, and the section bytes are checked directly. Risk: branch immediate recomposition bugs are subtle and architecture-specific.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/thumb2-function-relative-load.s`
Purpose: similar to `relax-thumb-ldr-literal.s`, but for `ldr lr, (_foo - 4)` under `.subsections_via_symbols`. It validates the exact relaxed encoding `5FF808E0`. Integration role: protects function-relative constant formation in Thumb-2.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/thumb2-movt-fixup.s`
Purpose: checks `ARM_RELOC_HALF_SECTDIFF` plus `ARM_RELOC_PAIR` emission for `movt` of a section-difference expression `_wilma-(LPC0_0+4)`. Important symbols are `_fred`, `_wilma`, and local `LPC0_0`. Study note: this covers a nontrivial relocation form where halfword fixups encode a sectdiff rather than a plain symbol address.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/thumb2-movw-fixup.s`
Purpose: verifies multiple `movw`/`movt` half relocations to distant `.data` symbols `L1` and `L2`, including pair records and offset handling after a `.space 70000`. Integration role: regression coverage for half-reloc offset computations when targets are large and repeated. Risk: relocation sorting/order and offset fields can break independently of instruction encoding.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/tvos-version-min-load-command.s`
Purpose: positive test for `.tvos_version_min` producing `LC_VERSION_MIN_TVOS`. The object is checked through `llvm-readobj --macho-version-min`. Integration role: legacy TVOS version-min load-command coverage.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/version-min-diagnostics.s`
Purpose: negative parser/range test for legacy `.ios_version_min`, `.macosx_version_min`, `.tvos_version_min`, and `.watchos_version_min`. It exhaustively checks invalid major/minor/update values and caret placement. Study note: this file is the legacy counterpart to the newer `.build_version` diagnostic tests.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/version-min-diagnostics2.s`
Purpose: warning behavior test when version-min directives do not match the target platform and when later directives override earlier ones. It runs the same source under `ios`, `watchos`, `tvos`, and `macosx` triples and checks platform-specific warnings plus notes to previous definitions. Integration role: preserves user-facing diagnostic quality across target inference paths.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/version-min.s`
Purpose: positive parsing/pretty-printing for well-formed legacy version-min directives across all four Darwin platforms. It also checks normalization of zero subminor values. Risk is parser normalization drift.

## `sources/llvm-project/llvm/test/MC/MachO/ARM/watchos-version-min-load-command.s`
Purpose: positive test for `.watchos_version_min` producing `LC_VERSION_MIN_WATCHOS`. Like the iOS/TVOS tests, it uses a strange but valid version number to isolate encoding from policy. Integration role: legacy watchOS load-command coverage.

## `sources/llvm-project/llvm/test/MC/MachO/absolute.s`
Purpose: symbol table test for `.set` and `=` expressions on Mach-O x86_64, distinguishing section-relative vs absolute results. `foo_set1`/`foo_equals` remain section symbols with `AltEntry` when based on `_foo + const`, while `foo_set2`/`foo_equals2` become `Abs` due to `_foo - _bar + const`; globals preserve the same distinction. Study note: this file documents Mach-O symbol-kind semantics for assigned expressions, which affects dead-strip and alternate-entry flags.

## `sources/llvm-project/llvm/test/MC/MachO/absolutize.s`
Purpose: tests when section-difference expressions are folded to plain constants versus when relocations remain necessary. Text-side differences like `_text_a - _text_b` can become immediates, but one residual `LOCAL_SECTDIFF` relocation remains, and data-side `_data_a + Ldata_expr_0` yields a `VANILLA` relocation. Integration role: validates MC expression simplification against Mach-O relocation capabilities.

## `sources/llvm-project/llvm/test/MC/MachO/addrsig.s`
Purpose: checks Mach-O `.addrsig` support on arm64 and the contents of `__llvm_addrsig`. Important symbols are `g1`, `g3`, `local`, `.Llocal`, while `.Lunseen` and `unseen` should not create visible symbol-table entries. Study note: this is symbol liveness/address-significance metadata rather than executable codegen.

## `sources/llvm-project/llvm/test/MC/MachO/alias.s`
Purpose: minimal regression for chained local aliases in relocations. `l_b = l_a` and `l_c = l_b`, then `.long l_c`, must still produce a relocation against `l_c`. Risk: alias collapsing could accidentally rewrite away the user-visible symbol chosen for relocation emission.

## `sources/llvm-project/llvm/test/MC/MachO/altentry.s`
Purpose: tests `.alt_entry` handling and alternate-entry flags for symbols at exact offsets into data/text atoms. `_baz`, `_offsetsym1`, `_offsetsym2`, and `_offsetsym3` must get `0x200` flags, while `_foo`, `_bar`, and `_offsetsym0` do not. Integration role: Mach-O-specific symbol metadata test important for linker/dead-strip semantics.

## `sources/llvm-project/llvm/test/MC/MachO/bad-darwin-x86_64-32-bit-abs-addr.s`
Purpose: negative x86_64 Darwin diagnostic for `mov $_f, %rsi`, which would require unsupported 32-bit absolute addressing in 64-bit mode. It protects a Mach-O target restriction rather than general x86 parsing. Risk: loosening this would silently emit invalid or non-Darwin-compatible code.

## `sources/llvm-project/llvm/test/MC/MachO/bad-darwin-x86_64-diff-relocs.s`
Purpose: negative coverage for unsupported x86_64 subtraction relocations involving undefined symbols or bare `.quad _foo - _bar`. The diagnostics distinguish generic unsupported subtraction from the stricter “symbol can not be undefined” cases. Study note: this documents expression classes that Mach-O x86_64 relocation format cannot encode.

## `sources/llvm-project/llvm/test/MC/MachO/bad-darwin-x86_64-reloc-expr.s`
Purpose: parser-side rejection of a non-relocatable arithmetic expression in a relocation context. `.quad (0x1234 + (4 * SOME_VALUE))` must fail with `expected relocatable expression`. Integration role: guards MCExpr validation before Mach-O lowering.

## `sources/llvm-project/llvm/test/MC/MachO/bad-indirect-symbols.s`
Purpose: negative test ensuring `.indirect_symbol` is only allowed in symbol pointer or stub sections. The invalid placement at label `x` must diagnose precisely. Study note: section-type context is part of the directive contract.

## `sources/llvm-project/llvm/test/MC/MachO/bad-macro.s`
Purpose: checks a warning for macros defined with named parameters that are never referenced by name in the body. The body still expands to two `movl` instructions, so this is about user guidance, not expansion failure. Risk: macro parser/pretty-printer changes could drop the warning or alter expansion text.

## `sources/llvm-project/llvm/test/MC/MachO/bad-reloc.s`
Purpose: tiny negative test for unsupported relocation expressions on Darwin x86_64. `.quad (0 - undef)` must fail. Integration role: protects a very small but easy-to-regress error path.

## `sources/llvm-project/llvm/test/MC/MachO/bss.s`
Purpose: verifies `.bss` produces a Mach-O `__DATA,__bss` section with zero file offset and the expected size/alignment. `_g0` is the only symbol under test. Study note: this is basic section classification and zero-fill layout coverage.

## `sources/llvm-project/llvm/test/MC/MachO/build-version-maccatalyst.s`
Purpose: positive parser/pretty-printer test for `.build_version macCatalyst,13,0`. It ensures the platform spelling is accepted under an iOS triple. Integration role: small but important platform-enum coverage.

## `sources/llvm-project/llvm/test/MC/MachO/build-version-with-sdk-version.s`
Purpose: positive object-encoding test for `.build_version ... sdk_version ...` on macOS. It checks `LC_BUILD_VERSION` fields `Platform: macos`, `Version: 10.13.2`, and `SDK: 10.14.1`. Risk: SDK packing bugs would show up here before linker/runtime consumption.

## `sources/llvm-project/llvm/test/MC/MachO/cfi-advance-loc-err.s`
Purpose: negative test for invalid CFI `advance_loc` generation when non-private labels split a CFI stream. `_bar` is allowed as `.alt_entry`, but `tmp0` and `.tmp1` before subsequent `.cfi_adjust_cfa_offset` directives must trigger errors. Study note: this protects unwind-table structural rules around atom boundaries and label visibility.

## `sources/llvm-project/llvm/test/MC/MachO/cgprofile.s`
Purpose: tests `.cg_profile` section emission and decoded call-graph profile entries. Important symbols are `a`, `freq`, `late`, `late2`, and `L.local`; only resolvable/global-enough profiles survive into `__LLVM,__cg_profile`. Integration role: metadata emission test for profile-guided tooling, with risk around symbol indexing/order.

## `sources/llvm-project/llvm/test/MC/MachO/chained-alias-offset.s`
Purpose: verifies chained aliases preserve offsets through symbol values. `l_b = l_a + 1` and `l_c = l_b` should both end up at value `0x1`, while `l_a` remains `0x0`. Study note: this is a pure symbol-resolution test, not relocation emission.

## `sources/llvm-project/llvm/test/MC/MachO/coal-sections-x86_64.s`
Purpose: checks deprecated coalesced section names still map into emitted sections, while producing warnings suggesting modern names. Symbols `_foo`, `_a`, `_b` are weak definitions in `__textcoal_nt`, `__const_coal`, and `__datacoal_nt`. Integration role: compatibility coverage for old Darwin assembly sources plus user-facing migration warnings.

## `sources/llvm-project/llvm/test/MC/MachO/comm-1.s`
Purpose: validates `.comm` symbol emission on i386 Mach-O, including size, alignment, and `NoDeadStrip`. Symbols `sym_comm_A/B/C/D` remain undefined externals with their size encoded in `Value`, and `sym_comm_D` carries alignment flags. Study note: Mach-O common symbols live in the symbol table rather than a concrete section at assembly time.

## `sources/llvm-project/llvm/test/MC/MachO/darwin-complex-difference.s`
Purpose: tests x86_64 subtraction relocation generation for algebraically equivalent expressions `_c - _d + 4` and `(_c - L0) - (_d - L1)`. Both should lower to `X86_64_RELOC_SUBTRACTOR` + `X86_64_RELOC_UNSIGNED` pairs against `_d` and `_c`. Risk: MC constant-folding must not over-simplify away relocatable structure.

## `sources/llvm-project/llvm/test/MC/MachO/darwin-version-min-load-command.s`
Purpose: broad policy test for inferred Darwin min-version/load-command emission from triples. It distinguishes legacy `LC_VERSION_MIN_*` for older triples, `LC_BUILD_VERSION` for newer platform spellings/simulators/macCatalyst/driverkit, and absence of version-min for plain `apple-darwin`. Integration role: high-value coverage for target-triple-to-load-command policy.

## `sources/llvm-project/llvm/test/MC/MachO/darwin-x86_64-diff-reloc-assign-2.s`
Purpose: regression ensuring differences of labels assigned to the same location fold to zero without relocations. `L_var2 - L_var1` and `L_var4 - L_var3` are both same-address expressions. Study note: protects against spurious reloc creation after `.set`/location assignments.

## `sources/llvm-project/llvm/test/MC/MachO/darwin-x86_64-diff-reloc-assign.s`
Purpose: regression for a subtraction relocation involving an assigned symbol `_base = .`. `.long (0x2000) + _start_ap_2 - _base` must emit the expected subtractor/unsigned pair and avoid crashing. Integration role: assigned-symbol participation in diff relocs is a subtle x86_64 Mach-O case.

## `sources/llvm-project/llvm/test/MC/MachO/darwin-x86_64-diff-relocs.s`
Purpose: comprehensive x86_64 Mach-O relocation matrix for branches, RIP-relative data accesses, absolute data pointers, and section/symbol differences across `__text` and `__data`. Important symbols `_foo`, `_g0.._g3`, local labels `L0..L3`, and many commented FIXMEs document intentional divergences from Darwin `as`. Study note: this file is a major reference for current LLVM behavior and known compatibility gaps.

## `sources/llvm-project/llvm/test/MC/MachO/darwin-x86_64-no-personality.s`
Purpose: checks compact unwind encoding for ordinary frame-based x86_64 functions with no personality routine. Functions `__Z3barPi`, `__Z3foov`, and `_main` should all emit `0x01000000`-style compact encodings in `__compact_unwind`. Integration role: unwind metadata ABI coverage for the common no-exception-handler case.

## `sources/llvm-project/llvm/test/MC/MachO/darwin-x86_64-nobase-relocs.s`
Purpose: regression proving that a same-section jump to a temporary label can be fully resolved without relocations when there is no intervening non-temporary base symbol. `jmp Lbar` is encoded directly, and the object must have zero relocations. Study note: this depends on atom/base-symbol selection rules in Mach-O.

## `sources/llvm-project/llvm/test/MC/MachO/darwin-x86_64-reloc-offsets.s`
Purpose: exhaustive test of x86_64 `SIGNED`, `SIGNED_1`, `SIGNED_2`, and `SIGNED_4` relocation kinds for RIP-relative memory operands with varying addends. It compares external symbol `_d` against local labels `L0` and `L1`, showing that local relocations use section-based references and must choose the right signed subtype to preserve the linker-visible addend. Integration role: this is a detailed ABI conformance test for x86_64 relocation encoding.

## `sources/llvm-project/llvm/test/MC/MachO/darwin-x86_64-reloc.s`
Purpose: broad x86_64 relocation suite covering branches, GOT/GOTPCREL, RIP-relative loads/stores, subtractor pairs, DWARF relocations, overlapping local/non-local labels, literal-section references, and GOT use in `cmpq`. Important symbols include `_foo`, `_bar`, `_prev`, `_f2`, `_f3`, `L4`, `L5`, `f6`, `L6`, and `_ext_foo`. Study note: this is one of the central reference files for Mach-O x86_64 relocation lowering behavior.

## `sources/llvm-project/llvm/test/MC/MachO/data.s`
Purpose: section layout/alignment test for `.data` with mixed scalar directives, `.org`, `.p2align`, and fill patterns. It checks the final section size, file offset, and alignment rather than raw bytes. Integration role: basic assembler data-fragment packing coverage.

## `sources/llvm-project/llvm/test/MC/MachO/debug_frame.s`
Purpose: verifies `.cfi_startproc/.cfi_endproc` can form an empty file-level frame and that `__debug_frame` gets only text relocations, not a relocation for the CIE pointer. Important symbol `_f` produces one FDE in `__DWARF,__debug_frame`. Risk: DWARF frame emission code often regresses on empty or file-scope CFI edge cases.

## `sources/llvm-project/llvm/test/MC/MachO/diff-with-two-sections.s`
Purpose: checks a section-difference expression across `__TEXT,__text` and `__TEXT,__eh_frame` can be resolved to zero here without relocations. `Ltmp4 = Leh_func_begin0-Ltmp3` is emitted into a coalesced `__eh_frame` section. Study note: this combines unusual section attributes with cross-section arithmetic.

## `sources/llvm-project/llvm/test/MC/MachO/direction_labels.s`
Purpose: verifies numeric forward/backward direction labels (`10b`, `0f`, `11f`, etc.) assemble correctly with no relocations and only the outer symbol `direction_labels` visible. Integration role: parser/symbol-table sanity test for local numeric labels on Mach-O. Risk is low but syntax handling is shared and easy to destabilize.

## `sources/llvm-project/llvm/test/MC/MachO/dollar-identifier.s`
Purpose: ensures `$` can appear in an identifier/expression context on Darwin x86_64, here via `.long $1`. The check is only for assembler round-trip text. Study note: this is a lexer/parser corner case.

## `sources/llvm-project/llvm/test/MC/MachO/eh-frame-reloc.s`
Purpose: ensures no relocations are emitted for a trivial `.cfi_startproc/.cfi_endproc` function across several 32-bit and 64-bit Darwin triples. `_bar` is the only symbol. Integration role: guards platform/version-specific unwind policy so empty/unneeded EH-frame relocs stay suppressed.

## `sources/llvm-project/llvm/test/MC/MachO/eh_symbol.s`
Purpose: confirms `llvm-mc` does not invent `foo.eh` symbols when emitting `.debug_frame`. The only expected symbol is `_f`. Study note: this is symbol-table hygiene around DWARF frame generation.

## `sources/llvm-project/llvm/test/MC/MachO/file.s`
Purpose: tests Mach-O handling of `.file` directives for DWARF line-table emission. The unnumbered `.file "bar/baz.s"` is ignored, while `.file 1 "dir/foo"` contributes to `__debug_line`. Integration role: assembler debug-info source file bookkeeping.

## `sources/llvm-project/llvm/test/MC/MachO/gcc-except-tab.s`
Purpose: checks assembly and object bytes for a small `__gcc_except_tab` using ULEB128 differences between local labels. Important labels are `Lexception0`, `Lttbase0`, `Lttbaseref0`, `Lcst_begin0`, and `Lcst_end0`. Study note: this is legacy exception-table encoding coverage rather than DWARF CFI.

## `sources/llvm-project/llvm/test/MC/MachO/gen-dwarf-cpp.s`
Purpose: verifies DWARF line-table generation respects preprocessor line markers and include paths. `# 100 "t.s" 1` and `# 3 "inc/g.s"` should produce file table entries for `t.s` and `g.s` with `inc` as an include directory, and the first instruction line maps to 102. Integration role: debug-info source mapping correctness for preprocessed assembly.

## `sources/llvm-project/llvm/test/MC/MachO/gen-dwarf-macro-cpp.s`
Purpose: regression for DWARF line info with macros in preprocessed assembly. The key goal is “don’t crash” and ensure `foo.S` appears in the line table after `.macro switcher` expansion. Risk: macro expansion and debug-location tracking interact in fragile ways.

## `sources/llvm-project/llvm/test/MC/MachO/gen-dwarf-producer.s`
Purpose: checks that `DEBUG_PRODUCER` from the environment overrides the DWARF `DW_AT_producer` string. `_bar` is only there to force a compile unit. Integration role: configurable debug metadata emission.

## `sources/llvm-project/llvm/test/MC/MachO/gen-dwarf.s`
Purpose: end-to-end DWARF generation test for Mach-O i386, covering `.debug_abbrev`, `.debug_info`, `.debug_aranges`, and `.debug_line`. Important visible symbols are `_bar`, `_foo`, `_baz`, and `_x`, with label DIEs emitted for the code labels. Study note: this is the canonical baseline for assembler-generated DWARF on Darwin.

## `sources/llvm-project/llvm/test/MC/MachO/gen-dwarf64.s`
Purpose: verifies `-dwarf64` produces DWARF64-formatted `.debug_info`, `.debug_frame`, and `.debug_aranges` on x86_64 Darwin. `_foo` with a tiny CFI region is enough to populate all three sections. Integration role: guards 64-bit DWARF container support, not just 64-bit target support.

## `sources/llvm-project/llvm/test/MC/MachO/i386-large-relocations.s`
Purpose: regression for very large i386 Mach-O relocation addends that cannot fit the 24-bit scattered-relocation format. References like `_bar+8`, `_bar+24`, and `_bar+16` in a huge `__DATA,__const` section must fall back to non-scattered `GENERIC_RELOC_VANILLA` against `__bss`. Study note: this is a format-limit fallback test.

## `sources/llvm-project/llvm/test/MC/MachO/indirect-symbols.s`
Purpose: comprehensive test of Mach-O indirect symbol table emission for symbol stubs and non-lazy symbol pointers. It mixes undefined externals (`_a`, `_d`), absolute aliases (`_c`, `_f`), and local section symbols (`_b`, `_e`) to verify indirect-symbol index entries such as `0x80000000` and `0xC0000000`. Integration role: key coverage for stub/pointer section metadata, not relocations.

## `sources/llvm-project/llvm/test/MC/MachO/invalid-section-index.s`
Purpose: negative stress test for Mach-O’s 255-section index limit on arm64 Darwin. It deliberately emits more than 255 sections (`sect0` through `sect257`) and expects `Too many sections!` followed by `Invalid section index!` errors. Study note: this is object-format limit enforcement, and the enormous repetitive body exists solely to cross the boundary.

## `sources/llvm-project/llvm/test/MC/MachO/jcc.s`
Purpose: byte-level sanity test for all i386 conditional jump mnemonics to nearby forward labels. It checks the exact section data and requires no relocations. Integration role: instruction encoding coverage for aliases like `ja/jnbe`, `je/jz`, `jc/jb`, etc.

## `sources/llvm-project/llvm/test/MC/MachO/lcomm-attributes.s`
Purpose: verifies `.lcomm` and `.zerofill` preserve external visibility when preceded or followed by `.globl`. Symbols `sym_lcomm_ext_A/B` and `sym_zfill_ext_A/B` all end up as extern section symbols in `__bss`. Study note: the file explicitly notes LLVM intentionally differs from Darwin `as` for one ordering case.

## `sources/llvm-project/llvm/test/MC/MachO/linker-option-1.s`
Purpose: parser/diagnostic test for `.linker_option`. It accepts string lists like `"a"` and `"a", "b"` and rejects numeric operands, trailing commas, and missing commas. Integration role: protects a Mach-O-specific metadata directive with user-facing diagnostics.

## `sources/llvm-project/llvm/test/MC/MachO/linker-option-2.s`
Purpose: object-encoding test for `.linker_option` load-command data. It checks two emitted linker-option records and their string payloads with `llvm-readobj --macho-linker-options`. Study note: pairs naturally with the previous parser-only file.

## `sources/llvm-project/llvm/test/MC/MachO/lit.local.cfg`
Purpose: Lit gate for the generic Mach-O MC x86 directory. It skips tests unless `X86` is in `config.root.targets`. Integration role is configuration-only.

## `sources/llvm-project/llvm/test/MC/MachO/loc.s`
Purpose: verifies `.file` and `.loc` generate a `__debug_line` section with a relocation back to `__text`. The single `nop` at `.loc 2 64 0` anchors line-table state for file `foo` after file-number remapping. Study note: this is low-level line-program emission coverage.

## `sources/llvm-project/llvm/test/MC/MachO/lto-set-conditional.s`
Purpose: tests `.lto_set_conditional`, which creates no-dead-strip aliases only if the referenced symbol ultimately becomes non-dead-strippable. Symbols `b`, `c`, `d`, `f`, `g` inherit from `a`, while `e` does not appear and `h` follows non-protected `m`; the `ERR` path checks identifier-only parsing. Integration role: linker/LTO metadata emission with deferred symbol resolution.

## `sources/llvm-project/llvm/test/MC/MachO/osx-version-min-load-command-with-sdk-errors.s`
Purpose: negative parser coverage for the `sdk_version` clause on legacy `.macosx_version_min`. It checks missing minor-version commas and missing integers. Study note: legacy and `.build_version` SDK parsers are exercised separately in this directory.

## `sources/llvm-project/llvm/test/MC/MachO/osx-version-min-load-command-with-sdk.s`
Purpose: positive encoding test for `.macosx_version_min ... sdk_version ...`, expecting `LC_VERSION_MIN_MACOSX` with both `Version` and `SDK` fields populated. Integration role: legacy SDK field encoding coverage.

## `sources/llvm-project/llvm/test/MC/MachO/osx-version-min-load-command.s`
Purpose: positive test for plain `.macosx_version_min` producing `LC_VERSION_MIN_MACOSX`. It uses `25.3.1` to isolate encoding from policy. Risk is low but this is a baseline Darwin load-command test.

## `sources/llvm-project/llvm/test/MC/MachO/pcrel-to-other-section.s`
Purpose: verifies a PC-relative call from `__TEXT,__StaticInit` to undefined `foo` gets a relocation in that section even though another section precedes it. The expected encoding is `E8FAFFFF FF` with one `GENERIC_RELOC_VANILLA`. Integration role: protects per-section PC-relative relocation offsets.

## `sources/llvm-project/llvm/test/MC/MachO/pending-labels.s`
Purpose: checks that relocations against temporary labels resolve to the correct real symbol or section at the same address when emitted later. The `.data` section contains a series of `L*- .` expressions that must map to `_function1`, `_function2`, `__text`, or `__text_cold` in subtractor/unsigned pairs. Study note: this covers delayed/pending label materialization in Mach-O symbol assignment.

## `sources/llvm-project/llvm/test/MC/MachO/pr19185.s`
Purpose: minimal no-crash regression around a function-level CFI block followed by a plain label `EH_frame0:`. There are no checks because the assertion is successful assembly. Integration role: protects a previously crashing edge case in CFI/frame bookkeeping.

## `sources/llvm-project/llvm/test/MC/MachO/previous.s`
Purpose: parser/pretty-printer test for `.previous` section stack behavior. It switches `.text -> .data -> previous -> previous` and checks that the active section toggles back correctly. Study note: this is assembler state-machine coverage.

## `sources/llvm-project/llvm/test/MC/MachO/pushsection.s`
Purpose: similar state-machine test for `.pushsection`/`.popsection`. It confirms nested pushes to `__DATA,__data` and `__TEXT,initcode` unwind back to the original `.text`. Integration role: stack-based section context management.

## `sources/llvm-project/llvm/test/MC/MachO/relax-jumps.s`
Purpose: checks i386 conditional jumps are relaxed to wide encodings when target distance exceeds short-branch range. The file inspects a hex dump after large `.space` regions to ensure the relaxed opcodes and displacements match expectations. Risk: branch relaxation is central assembler functionality and regressions are easy to miss without byte checks.

## `sources/llvm-project/llvm/test/MC/MachO/reloc-diff.s`
Purpose: tests 32-bit Mach-O `SECTDIFF` vs `LOCAL_SECTDIFF` selection for differences between local, external, and temporary labels in the same section. The six `.long` expressions force both external-aware and purely local difference relocations plus `PAIR` records. Study note: this documents how symbol visibility changes relocation flavor.

## `sources/llvm-project/llvm/test/MC/MachO/reloc-pcrel-offset.s`
Purpose: ensures PC-relative relocations use the correct stored offset on i386 Mach-O when calling a same-section symbol under `.subsections_via_symbols`. `_a`/`_b` share an address, and `call _a` yields a relocation at offset `0x1` against `__text`. Integration role: relocation-offset field correctness.

## `sources/llvm-project/llvm/test/MC/MachO/reloc-pcrel.s`
Purpose: broad 32-bit PC-relative relocation test for calls to local labels, non-local local definitions, undefined externals, and one section-difference expression. Important symbols are `_a`, `_b`, `_c`, `_d`, `L0`, `L1`; the checks show when calls resolve directly, use `VANILLA`, or require `LOCAL_SECTDIFF/PAIR`. Study note: this is the 32-bit counterpart to larger x86_64 relocation suites.

## `sources/llvm-project/llvm/test/MC/MachO/reloc.s`
Purpose: large generic Mach-O relocation test for i386 covering undefined symbol references, local self-references, section differences, varying relocation widths, constant sections, branch relocations, and weak definitions. Important symbols include `undef`, `local_a_ext`, `local_a_elt`, `bar`, `L0`, `L1`, `_f0`, `.objc_class_name_A`, and `_f1`. Integration role: foundational regression coverage for generic 32-bit Mach-O relocation lowering.

## `sources/llvm-project/llvm/test/MC/MachO/section-align-1.s`
Purpose: verifies symbol table and object layout alignment for a tiny one-byte text section. The comment notes the practical goal: symbol table alignment to 4 bytes in the resulting object. Study note: this is mostly container-layout coverage rather than code-generation semantics.

## `sources/llvm-project/llvm/test/MC/MachO/section-align-2.s`
Purpose: tests inter-section padding and section start addresses with `.data`, `.align`, and `.org`. Symbols `foo`, `bar`, and `baz` verify that `__data` begins at address `0x4`, `bar` lands at `0xC`, and `__const` follows at `0xD`. Integration role: section packing and file-offset/address accounting.

## `sources/llvm-project/llvm/test/MC/MachO/section-attributes.s`
Purpose: checks that `__TEXT,__objc_opt_ro` is emitted with no unexpected section attributes. The payload is a trivial `.long 0`; the real assertion is the attribute mask. Study note: protects default attribute inference for Objective-C optimizer sections.

## `sources/llvm-project/llvm/test/MC/MachO/section-flags.s`
Purpose: shows that instructions emitted in `.data` mark the section with `SomeInstructions`, while `.text` retains `PureInstructions`. Symbol `f0` is defined in `__data` after `movl $0, %eax`. Integration role: section-flag inference from fragment contents.

## `sources/llvm-project/llvm/test/MC/MachO/section-offset-overflow.s`
Purpose: negative test for section-offset overflow on Mach-O x86_64. A `.zero 0x100000000` between `.data` and `.const` must trigger `cannot encode offset of section`. Study note: this is container-format size-limit enforcement.

## `sources/llvm-project/llvm/test/MC/MachO/string-table.s`
Purpose: verifies undefined symbol names and relocations are recorded correctly in the Mach-O string table. `movl $a, b` produces two relocations and two undefined extern symbols `a` and `b`. Integration role: symbol-name storage and relocation symbol-index correctness.

## `sources/llvm-project/llvm/test/MC/MachO/symbol-diff.s`
Purpose: tests x86_64 subtraction relocation generation when a symbol in `__eh_frame` references a text label difference via `_g.eh: .quad LFB2-.`. It must emit `X86_64_RELOC_SUBTRACTOR` against `_g.eh` and `X86_64_RELOC_UNSIGNED` against `_g`. Study note: cross-section symbol differences inside coalesced EH-frame sections are a specialized Mach-O case.

## `sources/llvm-project/llvm/test/MC/MachO/symbol-flags.s`
Purpose: comprehensive symbol-attribute matrix for Mach-O directives like `.reference`, `.weak_reference`, `.weak_definition`, `.lazy_reference`, `.private_extern`, `.no_dead_strip`, `.symbol_resolver`, and `.desc`. The checks validate resulting `RefType`, `WeakRef`, `WeakDef`, `PrivateExtern`, `NoDeadStrip`, and raw desc-derived flags across many symbols. Integration role: this is the central symbol-flags behavioral spec for the assembler.

## `sources/llvm-project/llvm/test/MC/MachO/symbol-indirect.s`
Purpose: tests `.lazy_symbol_pointer`, `.non_lazy_symbol_pointer`, and `.indirect_symbol` together with local definitions, globals, and undefined externals. Symbols `sym_lsp_*` and `sym_nlp_*` verify section types, symbol kinds, and indirect-symbol table ordering. Study note: many commented-out FIXME blocks show still-missing compatibility diagnostics/support.

## `sources/llvm-project/llvm/test/MC/MachO/symbols-1.s`
Purpose: baseline symbol-table ordering and classification test for locals, global definitions, and global undefineds on both i386 and x86_64 Mach-O. Symbols `sym_local_*`, `sym_globl_def_*`, and `sym_globl_undef_*` all share address 0, so the test is mainly about symbol kind/order and Dysymtab partitioning. Integration role: fundamental sanity coverage for Mach-O symbol emission across 32-bit and 64-bit x86.

## `sources/llvm-project/llvm/test/MC/MachO/tbss.s`
Purpose: verifies `.tbss` creates a `__DATA,__thread_bss` section of type `ThreadLocalZerofill` with correct size/alignment and symbol values. `_a$tlv$init` starts at 0, `_b$tlv$init` at 8 due to the larger alignment. Study note: this is Mach-O thread-local zero-fill section coverage, not ELF TLS behavior.
