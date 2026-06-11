## `sources/binutils-gdb/gold/testsuite/aarch64_globals.s`
Defines absolute symbols `abs_0x1234`, `abs_0x11000`, `abs_0x45000`, and `abs_0x3600010000` via assembler equates. It is pure relocation input for AArch64 tests, mainly feeding `aarch64_relocs.s`; the chosen values span multiple 16-bit slices, so study it as boundary data for `MOV{Z,K}` relocation extraction.

## `sources/binutils-gdb/gold/testsuite/aarch64_pr23870_bar.c`
Minimal provider of `int bar(void)` returning `0x55`. It is one side of a three-file regression test; risk is essentially nil except that the exact constant is part of the linker/relocation contract exercised by callers.

## `sources/binutils-gdb/gold/testsuite/aarch64_pr23870_foo.c`
Defines `foo(int (*bar)(void))`, a callback-based verifier that returns success only if `bar()` yields `0x55`. It depends only on the function-pointer ABI and integrates with `aarch64_pr23870_main.S`; the test isolates whether an address materialized in assembly actually calls the intended function.

## `sources/binutils-gdb/gold/testsuite/aarch64_pr23870_main.S`
AArch64 entry point `main` materializes the full absolute address of `bar` using `movz` plus chained `movk` relocations (`:abs_g3:` through `:abs_g0_nc:`), then calls `foo`. It integrates the C helpers above and is a focused regression for absolute-address relocation handling; study the four-slice address construction sequence.

## `sources/binutils-gdb/gold/testsuite/aarch64_reloc_none.s`
Creates `_start`, emits `.reloc 0, R_AARCH64_NONE, foo`, and defines executable sections `.foo` and `.bar`. Its role is to check that a no-op relocation can still express section reachability for garbage collection; the important risk is linker code incorrectly treating `R_AARCH64_NONE` as semantically irrelevant for GC roots.

## `sources/binutils-gdb/gold/testsuite/aarch64_reloc_none.sh`
Shell oracle for the previous assembly: it greps output to ensure `foo` survives and `bar` is discarded under `--gc-sections`. It depends on a textual dump file `aarch64_reloc_none.stdout`; brittleness is high because symbol-name formatting changes would fail the test even if semantics stay correct.

## `sources/binutils-gdb/gold/testsuite/aarch64_relocs.s`
Dense AArch64 relocation corpus covering unsigned and signed absolute `MOVW` forms: `UABS_G0/G1/G2/G3`, `_NC` variants, and `SABS_G0/G1/G2`, all against the absolute symbols from `aarch64_globals.s`. It has no runtime purpose; study it as carefully chosen addend/range cases for linker relocation calculation and overflow policy.

## `sources/binutils-gdb/gold/testsuite/aarch64_relocs.sh`
Validates the disassembly/relocation dump from `aarch64_relocs.s` by checking both decoded immediates and relocation annotations around each label. Integration is entirely text-based against `aarch64_relocs.stdout`; risk is verbosity and fragility, but it gives very precise failure localization per relocation flavor.

## `sources/binutils-gdb/gold/testsuite/aarch64_tlsdesc.s`
Small TLSDESC test fragment: `test` uses `adrp`, `ldr`, `add`, `.tlsdesccall`, and `blr` against TLS symbol `var` in `.tbss`. It exercises `R_AARCH64_TLSDESC_*` relocation synthesis and descriptor addressing; study the paired `adrp/ldr/add` sequence as the expected ABI shape.

## `sources/binutils-gdb/gold/testsuite/aarch64_tlsdesc.sh`
Parses `aarch64_tlsdesc.stdout` to verify that the GOT/TLSDESC address implied by relocation records matches the immediates seen in `ldr` and `add`, and that `adrp` resolves to page `0`. Dependencies are standard text tools plus a stable dump format; the risk is formatting sensitivity rather than semantic ambiguity.

## `sources/binutils-gdb/gold/testsuite/arm_abs_global.s`
ARM/Thumb assembly that references external globals/functions via `movt/movw` and `.word` entries, with `_arm_test`, `_thumb_test`, and `_data_test`. It is designed to force absolute relocations against shared-library symbols so gold must decide between `R_ARM_JUMP_SLOT` and `R_ARM_ABS32`; study the ARM vs Thumb relocation sites.

## `sources/binutils-gdb/gold/testsuite/arm_abs_global.sh`
Checks that symbols referenced from `arm_abs_global.s` get the expected relocation kinds, especially PLT-producing `R_ARM_JUMP_SLOT` for function-like references. It integrates with `arm_abs_lib.s` and a generated `arm_abs_global.stdout`; the main risk is reliance on exact relocation naming in tool output.

## `sources/binutils-gdb/gold/testsuite/arm_abs_lib.s`
Shared-library side for the absolute-relocation test, exporting ARM and Thumb functions plus common symbol `_abs32_global`. Important symbols are `_movt_abs_global`, `_movw_abs_global`, `_thm_*`, `_abs32_global_plt`, and `_abs32_global`; it exists solely to give the linker external targets with differing semantics.

## `sources/binutils-gdb/gold/testsuite/arm_attr_merge.sh`
Simple checker for ARM EABI attribute merging, looking specifically for `Tag_MPextension_use: Allowed` in multiple outputs. It pairs with the `arm_attr_merge_*` assembly files; risk is that the test is intentionally crude and only covers one merged attribute result.

## `sources/binutils-gdb/gold/testsuite/arm_attr_merge_6a.s`
Attribute input with `.cpu cortex-a9`, `.fpu softvfp`, and raw `.eabi_attribute 70, 1`. It contributes one side of an attribute-merge scenario; study note: tag `70` is referenced numerically here, unlike the named form in another file.

## `sources/binutils-gdb/gold/testsuite/arm_attr_merge_6b.s`
Nearly identical to `6a` but omits the explicit MP extension attribute. Its integration role is to test default-vs-explicit merge behavior; risk is low because the file is just metadata, not code.

## `sources/binutils-gdb/gold/testsuite/arm_attr_merge_7a.s`
Another attribute input using raw `.eabi_attribute 70, 1` with the same CPU/FPU settings. It pairs with `7b` to confirm numeric and symbolic spellings merge identically.

## `sources/binutils-gdb/gold/testsuite/arm_attr_merge_7b.s`
Uses `.eabi_attribute Tag_MPextension_use, 1`, the named equivalent of tag `70`. This is useful study material for how gas accepts both raw and symbolic ARM attribute forms; the linker is expected to normalize them.

## `sources/binutils-gdb/gold/testsuite/arm_bl_in_range.s`
Constructs ARM `bl` calls whose forward and backward targets are just within branch range, using `.space` padding and split sections `.text.pre`/`.text.post`. It is a pure layout-sensitive input; study the deliberate padding and section placement rather than the trivial `bx lr` bodies.

## `sources/binutils-gdb/gold/testsuite/arm_bl_out_of_range.s`
Like the previous file, but the padding/alignment forces `bl` targets just out of range so the linker must insert veneers/stubs. Important details are `.align 8` for predictable stub addresses and the section split; risk is architecture/address brittleness by design.

## `sources/binutils-gdb/gold/testsuite/arm_branch_in_range.sh`
Greps disassembly outputs for exact encodings and target addresses of in-range ARM/Thumb branch instructions, covering `bl`, `blx`, `b.n`, and `beq.n`. It integrates several source files not all shown here; the test is intentionally exact and therefore sensitive to formatting or disassembler style changes.

## `sources/binutils-gdb/gold/testsuite/arm_branch_out_of_range.sh`
Verifies that out-of-range branch cases are rewritten through stubs, checking both the call sites and the veneer bodies/literals in multiple ARM and Thumb modes. The integration role is to pin down gold’s branch-relaxation output; study it as a catalogue of expected veneer shapes.

## `sources/binutils-gdb/gold/testsuite/arm_cortex_a8.sh`
Text-based validator for the Cortex-A8 branch-erratum workaround, checking rewritten branch sequences in several outputs. It depends on the specific assembly layouts below; risk is that it encodes exact stub placement and instruction selection.

## `sources/binutils-gdb/gold/testsuite/arm_cortex_a8_b.s`
Thumb `b.w` test case on `.cpu cortex-a8`, with spacing that places `_test` near a hazard boundary and aligns the stub table predictably. It exists to provoke the A8 workaround for an unconditional branch; study the `.space 2042` and late `.align 12`.

## `sources/binutils-gdb/gold/testsuite/arm_cortex_a8_b_cond.s`
Variant of the previous case using `beq.w _func` instead of `b.w`. Its role is to check the linker’s conditional-branch workaround sequence rather than the unconditional form.

## `sources/binutils-gdb/gold/testsuite/arm_cortex_a8_b_local.s`
More complex local-section variant with `.text.0/.1/.2`, two local Thumb targets `.Lfunc1/.Lfunc2`, and two tests. It exercises the workaround on local branches across input sections; notable risk is a probable typo in `.size .Lfunc2,.-.Lfunc1`, which may itself be part of preserving historical assembler output.

## `sources/binutils-gdb/gold/testsuite/arm_cortex_a8_bl.s`
Cortex-A8 workaround case for `bl _func` in Thumb mode. Integration mirrors `arm_cortex_a8_b.s`, but the ABI significance is link-and-return preservation rather than plain branch.

## `sources/binutils-gdb/gold/testsuite/arm_cortex_a8_blx.s`
Tests `blx _func` from Thumb to ARM state, and explicitly switches to `.arm` before the stub table so disassembly prints veneers in the intended mode. The comment about missing mapping symbols is important study context for why the file shape looks odd.

## `sources/binutils-gdb/gold/testsuite/arm_cortex_a8_local.s`
Local conditional-branch variant using `bpl.w .Lfunc` rather than an external/global symbol. It isolates workaround behavior for local control flow without relocations.

## `sources/binutils-gdb/gold/testsuite/arm_cortex_a8_local_reloc.s`
Similar multi-section local branch setup, but with a plain `b.w .Lfunc` that still requires inter-section relocation processing. It helps distinguish purely local codegen from relocation-aware branch handling.

## `sources/binutils-gdb/gold/testsuite/arm_exidx_test.s`
ARM EHABI input that emits `.fnstart/.cantunwind/.fnend` in `.text.answer` and an empty function in `.text.empty`, then references `__exidx_start`/`__exidx_end(got)` from `.data`. It targets `.ARM.exidx/.ARM.extab` generation and symbol handling; study the empty function and GOT references as the interesting edge cases.

## `sources/binutils-gdb/gold/testsuite/arm_exidx_test.sh`
Ensures the output has `.ARM.exidx` with link-order semantics, `.ARM.extab` as alloc-only progbits, and no dynamic relocations for `__exidx_start`/`__exidx_end`. It is a concise ABI check for ARM exception index metadata; failure would point to section-flag or dynamic-symbol mishandling.

## `sources/binutils-gdb/gold/testsuite/arm_farcall_arm_arm.s`
Minimal ARM-to-ARM far call: `_start` does `bl bar`, with comments indicating `.text` and `.foo` are placed far apart by the test harness. It is pure veneer input; the key study point is the intentional section-address separation.

## `sources/binutils-gdb/gold/testsuite/arm_farcall_arm_arm.sh`
Checks that the far ARM call is rewritten to an `ldr pc, [pc, #-4]` veneer with the expected literal target address. It integrates the previous assembly and is sensitive to exact stub encoding.

## `sources/binutils-gdb/gold/testsuite/arm_farcall_arm_arm_be8.sh`
Big-endian BE8 version of the previous checker, expecting the literal word bytes swapped appropriately. Study note: it isolates endianness effects on veneer data rather than control-flow logic.

## `sources/binutils-gdb/gold/testsuite/arm_farcall_arm_thumb.s`
ARM-to-Thumb far-call input: `_start` branches to Thumb function `bar` placed far away in `.foo`. The important symbol/configuration is `.thumb_func bar`, which forces interworking veneer generation.

## `sources/binutils-gdb/gold/testsuite/arm_farcall_arm_thumb.sh`
Validates ARM-to-Thumb veneers for default and v5T modes, checking both control instructions and literal words. There is a visible typo: the second half uses `chck` instead of `check`, which is itself a noteworthy test risk if executed literally.

## `sources/binutils-gdb/gold/testsuite/arm_farcall_thumb_arm.s`
Thumb-to-ARM far-call input with two `bl bar` sites, one very far and one closer, so the linker may need different stub strategies in the same section. It is useful study material for mixed veneer selection and Thumb/ARM state switching.

## `sources/binutils-gdb/gold/testsuite/arm_farcall_thumb_arm.sh`
Checks that the output contains both a full interworking veneer (`bx pc`, `nop`, literal load) and a shorter form, plus a separate v5T expectation set. Integration is with the previous source; risk is exact-address dependency.

## `sources/binutils-gdb/gold/testsuite/arm_farcall_thumb_thumb.s`
Thumb-to-Thumb far-call input with `_start` calling a far Thumb target `bar`. Like other farcall sources, it is intentionally tiny because the linker layout, not source complexity, is what matters.

## `sources/binutils-gdb/gold/testsuite/arm_farcall_thumb_thumb.sh`
Verifies several Thumb-to-Thumb veneer shapes: default, v5T interworking, v6-M, and v7-M. It is a good study index for architecture-specific stub strategies; note the final v7-M block appears to grep `arm_farcall_thumb_thumb_6m.stdout` again, which looks suspicious.

## `sources/binutils-gdb/gold/testsuite/arm_farcall_thumb_thumb_be8.sh`
BE8-oriented checker for Thumb-to-Thumb veneer bytes, matching raw halfwords rather than mnemonic text. Its role is purely endian-sensitive validation of the veneer blob.

## `sources/binutils-gdb/gold/testsuite/arm_fix_1176.s`
Cross-state call case for the ARM1176 workaround: ARM function `func_to_branch_to` and Thumb `_start` calling it from `.foo`. It is intentionally minimal so the linker’s `bl` vs `blx` choice can be observed cleanly.

## `sources/binutils-gdb/gold/testsuite/arm_fix_1176.sh`
Asserts which opcode form (`bl` or `blx`) should appear for several architecture/workaround configurations. Integration depends on different test harness outputs; the value here is documenting default policy by target CPU level.

## `sources/binutils-gdb/gold/testsuite/arm_fix_v4bx.s`
Tiny ARM file containing `bx r0` and `bx r15`, aligned on 256-byte boundaries for predictable matching. It exists only to test `--fix-v4bx` transformations, so the raw `bx` sites are the important symbols.

## `sources/binutils-gdb/gold/testsuite/arm_fix_v4bx.sh`
Checks three modes: plain `--fix-v4bx`, `--fix-v4bx-interworking`, and no fix. It verifies rewritten sequences like `mov pc, r0` or a `tst/moveq/bx` sequence; risk is that the test is tightly coupled to exact canonical rewrites.

## `sources/binutils-gdb/gold/testsuite/arm_target1.s`
Single relocation test using `.word foo(target1)` followed by label `foo`. It is a direct input for `--target1-abs` and `--target1-rel`, with no runtime role.

## `sources/binutils-gdb/gold/testsuite/arm_target1_abs.sh`
Checks the `.text` contents after linking under `--target1-abs`, expecting absolute encoding of `foo = 0x8004`. It relies on `objdump`-style section dumps and tolerates endianness through regex alternation.

## `sources/binutils-gdb/gold/testsuite/arm_target1_rel.sh`
Companion checker for `--target1-rel`, expecting relative value `foo - 0x8000 = 4`. Study note: the script structure mirrors the ABS case, making the semantic delta very easy to compare.

## `sources/binutils-gdb/gold/testsuite/arm_target2.s`
Expands the same idea for `R_ARM_TARGET2`, with four `.word foo(+addend)(target2)` cases including large addends. It is purely an input corpus for ABS/REL/GOT-REL policy tests.

## `sources/binutils-gdb/gold/testsuite/arm_target2_abs.sh`
Validates `--target2=abs` by checking four expected absolute words in `.text`. The chosen addends cover ordinary, small-offset, large high-bit, and mixed cases.

## `sources/binutils-gdb/gold/testsuite/arm_target2_got_rel.sh`
Checks `--target2=got-rel`, verifying both transformed `.text` values and the `.got` entry holding `foo`. This is the most integration-heavy `target2` script because it reasons about two sections and GOT placement.

## `sources/binutils-gdb/gold/testsuite/arm_target2_rel.sh`
Validates `--target2=rel`, expecting each word to be `foo - location + addend`. It is the relative-policy counterpart to the ABS and GOT-REL cases.

## `sources/binutils-gdb/gold/testsuite/arm_target_lazy_init.s`
Contains only a `.text` `nop`. It is likely just a harmless object input to trigger linker target setup/lazy initialization elsewhere; by itself there are no interesting symbols or risks beyond its emptiness.

## `sources/binutils-gdb/gold/testsuite/arm_thm_jump11.s`
Thumb `b.n` range-edge test with backward and forward targets in split sections and carefully chosen padding. The typo `.type _backword_target` is visible, but the actual symbol label is `_backward_target`; this is mainly a relocation-range layout input.

## `sources/binutils-gdb/gold/testsuite/arm_thm_jump8.s`
Same structure as `arm_thm_jump11.s`, but for conditional `beq.n` and the shorter `R_ARM_THM_JUMP8` range. Study the paired files together to see how only the relocation class changes.

## `sources/binutils-gdb/gold/testsuite/arm_unaligned_reloc.s`
Creates deliberately unaligned `ABS32`, `REL32`, and `ABS16` data relocations by inserting a one-byte `padding` object before symbolized words/shorts. It is a focused static-data test; the visible comments explain why nonzero addends are used to keep disassembly readable.

## `sources/binutils-gdb/gold/testsuite/arm_unaligned_reloc.sh`
Checks both the linked image values and the relocation records for the unaligned data test. It integrates two outputs (`.stdout` and `_r.stdout`); failure would indicate either incorrect relocation math or incorrect preservation of unaligned relocation entries.

## `sources/binutils-gdb/gold/testsuite/basic_test.cc`
Large standalone C++ relocation smoke test covering global/static/BSS references, switch jump tables, label addresses, vtables, inline functions, pointer-to-member uses, constructors/destructors, and more. Important symbols are the numbered `t*` variables/functions and classes `t16a/t16b/t18a/t20a`; study it as a catalogue of relocation-producing language features rather than application logic.

## `sources/binutils-gdb/gold/testsuite/binary.in`
Plain text payload used as raw binary input for `--format binary` tests. Its sole integration role is to provide known contents and size for symbolized binary embedding.

## `sources/binutils-gdb/gold/testsuite/binary_test.cc`
Runtime test for binary input support, using linker-provided symbols `_binary_binary_txt_{start,end,size}` and asserting that contents match `binary.in`. Dependencies are libc headers and gold’s naming convention for binary symbols; the key study point is that `_size` is treated as an address-sized integer value.

## `sources/binutils-gdb/gold/testsuite/binary_unittest.cc`
Internal unit test for `Binary_to_elf`, not an external linker invocation. It reads the current executable, converts it to an ELF object via `Binary_to_elf`, verifies section layout and synthesized symbols through `Object`/`Sized_relobj_file`, and checks target selection through `parameters`; risk is tight coupling to gold internals and test-target macros.

## `sources/binutils-gdb/gold/testsuite/common_test_1.c`
Tests common-symbol placement order: arrays `c1`..`c9` should be sorted by size descending, and aligned ints `a1`..`a9` by alignment descending. It is a runtime assertion harness for linker BSS/common layout, not a semantic program.

## `sources/binutils-gdb/gold/testsuite/common_test_1_v1.c`
Deliberately incorrect variant of `common_test_1.c` used for incremental-link testing. The reversed assertions make it useful as a “bad old object” that should later be replaced.

## `sources/binutils-gdb/gold/testsuite/common_test_1_v2.c`
Relaxed incremental variant asserting only inequality, reflecting that incremental updates need not preserve original common-symbol ordering guarantees. Study it as documentation of what gold does not promise after incremental relayout.

## `sources/binutils-gdb/gold/testsuite/common_test_2.c`
Executable-side file for common-symbol name conflict testing; it declares external `c1()` and calls it from `fn()`. The integration role is to create a reference that may resolve against a versioned shared-library symbol with the same base name as a common symbol.

## `sources/binutils-gdb/gold/testsuite/common_test_3.c`
Shared-library-side definition of `c1_v1` exported as `c1@@VER1` via `.symver`. It provides the versioned function symbol used to test resolution against common-symbol naming conflicts.

## `sources/binutils-gdb/gold/testsuite/constructor_test.cc`
Constructor/destructor ordering test using globals `c1v`, `c2v1`, `c2v2`, counters, and `atexit`. It checks that constructors, `atexit` handlers, and destructors unwind in the expected order; study the assertions in `c1::~c1` and `atexit_function` for the actual contract.

## `sources/binutils-gdb/gold/testsuite/copy_test.cc`
Main executable for copy-relocation testing, referencing `b`, `l`, and protected `ip` from DSOs while also misaligning BSS with `static char c`. It checks correct values, alignment of copied `long long l`, and non-copy handling of protected `ip` via pointer indirection.

## `sources/binutils-gdb/gold/testsuite/copy_test_1.cc`
Defines exported variable `char b = 1`. It is a trivial DSO-side provider whose only job is to trigger a small copy relocation in `copy_test.cc`.

## `sources/binutils-gdb/gold/testsuite/copy_test_2.cc`
Defines `long long l = 2` and protected symbol `int ip __attribute__((visibility("protected"))) = 3`. This file drives both normal copy-reloc behavior (`l`) and forbidden protected-copy behavior (`ip`).

## `sources/binutils-gdb/gold/testsuite/copy_test_protected.cc`
Executable that directly references protected symbol `ip`, expecting a link-time error because a copy relocation cannot be created. It is intentionally not a runnable test; the important dependency is linker diagnostics, not runtime.

## `sources/binutils-gdb/gold/testsuite/copy_test_protected.sh`
Greps the linker stderr for `protected symbol .ip.` to confirm the expected failure mode. It is diagnostic-text based and therefore mildly brittle, but the semantic intent is clear.

## `sources/binutils-gdb/gold/testsuite/copy_test_relro.cc`
Runtime test that copy relocations for read-only/RELRO-like data remain protected after relocation. Symbols `p`, `b`, `q`, `c`, plus local `cp` and `qp` in `.rodata`, are probed with intentional writes caught via `SIGSEGV`; study it as a combined relocation-plus-memory-protection test.

## `sources/binutils-gdb/gold/testsuite/copy_test_relro_1.cc`
Provider definitions for the previous test: `p = &a`, constant array `b`, constant `c`, and constant pointer `q = &c`. It creates DSO-side read-only data whose copies or references must preserve protection semantics.

## `sources/binutils-gdb/gold/testsuite/copy_test_v1.cc`
Deliberately wrong incremental-test predecessor for `copy_test.cc`, identical except it asserts `l == 3`. Its integration role is to be incrementally replaced by the corrected object.

## `sources/binutils-gdb/gold/testsuite/debug_msg.cc`
Purpose-built undefined-reference and ODR-diagnostic source. Important symbols include `badref1`, `badref2`, `fn_array`, template `testfn`, `Base`/`Derived`, and the intentionally colliding ODR declarations from other files; study it as an input designed to make linker diagnostics cite source locations and multiple-definition heuristics.

## `sources/binutils-gdb/gold/testsuite/debug_msg.sh`
Large diagnostic oracle for `debug_msg.cc`, checking undefined-reference source mapping, compressed-debug behavior, shared-object behavior, and ODR violation detection/non-detection. It depends heavily on regexes against file names and line numbers; this is one of the more brittle but highest-signal diagnostic tests in the set.

## `sources/binutils-gdb/gold/testsuite/defsym_test.c`
Defines hidden `foo()` and calls undefined `bar()`, expecting `bar` to be created via `--defsym` from `foo`. The test is about copied symbol type/visibility rather than program behavior.

## `sources/binutils-gdb/gold/testsuite/defsym_test.sh`
Checks the symbol table for `bar` as `FUNC GLOBAL HIDDEN`. It is a compact verifier that `--defsym` preserves more than just the address.

## `sources/binutils-gdb/gold/testsuite/discard_locals_relocatable_test.c`
Relocatable-output test for `--discard-locals`/`--discard-all`, manually creating local label `.Lshould_be_discarded` and a relocation that should preserve `.LC0`. The call to `print_func("local string")` makes the compiler emit a string label, and the inline asm `.dc.a .LC0 - .` forces it to matter.

## `sources/binutils-gdb/gold/testsuite/discard_locals_test.c`
Simpler local-symbol discard test that creates `.Lshould_be_discarded` and, on i386, `.Xshould_be_discarded`. It has no logic beyond ensuring the object contains discardable local symbols.

## `sources/binutils-gdb/gold/testsuite/discard_locals_test.sh`
Checks that discardable locals disappear from normal output while `.LC0` survives in relocatable outputs. It integrates both previous C sources and output symbol tables; study it as a precise distinction between “discard all locals” and “keep locals still referenced by relocations.”

## `sources/binutils-gdb/gold/testsuite/dwp_test.h`
Shared header for the DWP tests, declaring classes `C1/C2/C3`, globals `c3`, `v2`..`v5`, numerous functions, inline `f13i`, and string-constant macros. Its main role is to force cross-TU references and repeated type units in DWARF/DWO output.

## `sources/binutils-gdb/gold/testsuite/dwp_test_1.cc`
One half of the DWP/two-file C++ test, implementing many cross-TU reference cases: code-to-code, code-to-data, data-to-data, function pointers, inline address equality, and string constant comparisons. Important symbols are `p6/p7/p8/p9/pfn`, `f11a`, `t12`..`t18`; study it as high-level source corresponding to the generated `.s` DWO fixtures.

## `sources/binutils-gdb/gold/testsuite/dwp_test_1.s`
Generated assembly plus extensive `.debug_*`, `.debug_* .dwo`, and COMDAT type-unit sections for `dwp_test_1.cc`. Its integration role is to provide compiler-stable DWARF/DWO input for `dwp`; the key things to study are the presence of `.debug_types.dwo`, `.debug_info.dwo`, `.debug_addr`, and repeated type units for `C1/C2/C3`, not the exact instruction stream.

## `sources/binutils-gdb/gold/testsuite/dwp_test_1.sh`
DWP output checker ensuring the merged `.debug_info.dwo` contains the expected counts of compile units, type units, and names like `C1`, `C2`, `C3`, and `testcase*`. It is count-based rather than location-based, which makes it more robust than many dump greps.

## `sources/binutils-gdb/gold/testsuite/dwp_test_1b.cc`
Small companion TU defining global `C3 c3` and `t16a()`. It exists mainly to create another DWO/DWARF contribution and a concrete definition of `c3` referenced across files.

## `sources/binutils-gdb/gold/testsuite/dwp_test_1b.s`
Generated assembly/DWO fixture for `dwp_test_1b.cc`, containing `c3`, `_Z4t16av`, and associated `.debug_types.dwo`/`.debug_info.dwo`. Like the other generated `.s` files, it is ABI-tooling input whose value is in the DWARF sections, not the tiny code body.

## `sources/binutils-gdb/gold/testsuite/dwp_test_2.cc`
Other half of the DWP source pair, defining `C1::t1_2`, globals `v2`..`v5`, `f10`, `f11b`, `C3::f4`, `f13`, string-return functions, `t17data`, and `f18`. It complements `dwp_test_1.cc` by owning most definitions that the first file references.

## `sources/binutils-gdb/gold/testsuite/dwp_test_2.s`
Generated assembly/DWO fixture for `dwp_test_2.cc`, with code/data plus large DWARF/DWO sections. Study note: the switch jump table in `f18` and the repeated type-unit metadata are the notable binary-tooling features.

## `sources/binutils-gdb/gold/testsuite/dwp_test_2.sh`
Same style as `dwp_test_1.sh`, checking compile-unit and type-unit counts and repeated names after DWP processing. It validates the second source-set’s merged debug package behavior.

## `sources/binutils-gdb/gold/testsuite/dwp_test_main.cc`
Main program that initializes `v3`/`v5`, instantiates `C1` and `C2`, and asserts all cross-file test cases. It ties together the DWP example sources at runtime while also serving as another debug-info contributor.

## `sources/binutils-gdb/gold/testsuite/dwp_test_main.s`
Generated assembly/DWO fixture for `dwp_test_main.cc`, including assertion callsites, local variables `c1/c2/i`, and associated debug sections. Its integration role is to provide a main-TU DWO stream for package merging; the sheer amount of `.debug_*` data is the real payload.

## `sources/binutils-gdb/gold/testsuite/dyn_weak_ref.sh`
Greps the symbol table to ensure `weak_ref` remains `WEAK UND` in the final output. It is a narrow regression against symbol-binding strengthening when dynamic and static weak references are both seen.

## `sources/binutils-gdb/gold/testsuite/dyn_weak_ref_1.c`
Executable/DSO input declaring weak external `weak_ref`, storing it in `ptr1`, and defining `main`. Its role is to make gold observe a weak relocation/reference from one side of the link.

## `sources/binutils-gdb/gold/testsuite/dyn_weak_ref_2.c`
Second weak-reference input, also storing `weak_ref` in `ptr2`. Together with `_1.c`, it tests that combined dynamic/static observation does not turn the symbol strong.

## `sources/binutils-gdb/gold/testsuite/dynamic_list.sh`
Checker for `--dynamic-list` and related options, expecting selected functions, methods, RTTI symbols, and data (`t20v`) to appear in dynamic output. It uses names from `basic_test.cc`, so its integration role is symbol-visibility verification rather than runtime behavior.

## `sources/binutils-gdb/gold/testsuite/dynamic_list_2.cc`
Runtime verifier for `--dynamic-list` with shared libraries: `test_foo()` should be overrideable while `test_bar()` should remain symbolically bound to the original. It depends on the two library sources below and encodes the semantic distinction in return strings.

## `sources/binutils-gdb/gold/testsuite/dynamic_list_lib1.cc`
Override library exporting `foo()` and `bar()` that both return `"override"`. Its purpose is to be preloaded/resolved against `dynamic_list_lib2.cc` so the linker’s dynamic-list policy decides which override actually wins.

## `sources/binutils-gdb/gold/testsuite/dynamic_list_lib2.cc`
Original library defining `foo()`, `bar()`, and wrappers `test_foo()`/`test_bar()` that call them. It is the primary subject of the dynamic-list test: one symbol should remain preemptible, the other should bind locally.

## `sources/binutils-gdb/gold/testsuite/eh_test_2.sh`
Sanity-checker ensuring `.eh_frame_hdr` exists and is larger than 8 bytes. It is intentionally minimal: not validating contents, only that a plausible header was emitted.

## `sources/binutils-gdb/gold/testsuite/eh_test_a.cc`
Tiny template-instantiation source defining `bar(C*)` and explicitly instantiating `bar<int>`. It exists to create duplicate EH/COMDAT-ish template material across objects.

## `sources/binutils-gdb/gold/testsuite/eh_test_b.cc`
Defines `foo()`, the same template instantiation as `eh_test_a.cc`, and a `main()` that throws/catches an `int`. This is the actual runtime EH test; the duplicated template instantiation likely exercises frame/header merging around multiple TUs.

## `sources/binutils-gdb/gold/testsuite/ehdr_start_def.cc`
User definition of `char __ehdr_start[] = { 'a','b','c','d' }`. Its only purpose is to ensure gold does not override a user-defined `__ehdr_start` with the linker-defined ELF-header symbol.

## `sources/binutils-gdb/gold/testsuite/ehdr_start_test.cc`
Parameterized runtime test for `__ehdr_start`, using `config.h` macros to cover undefined, weak, user-defined, and linker-defined cases. Important dependencies are `elfcpp` constants and build-time macros like `EHDR_START_WEAK`/`EHDR_START_USER_DEF`; study it as documentation of the symbol’s intended semantics.

## `sources/binutils-gdb/gold/testsuite/ehdr_start_test_4.sh`
Symbol-table checker expecting `U __ehdr_start` in the fourth test variant. It validates the “left undefined” configuration rather than runtime behavior.

## `sources/binutils-gdb/gold/testsuite/empty_command_line_test.sh`
Directly invokes `gcctestdir/ld` with empty or unterminated group/lib command lines and checks for specific error text. It is a command-line UX regression test; the only real risks are environment assumptions (`gcctestdir/ld`) and exact wording drift.

## `sources/binutils-gdb/gold/testsuite/exception_test.h`
Shared declarations `bool t1();` and `void f1();` for cross-file exception tests. It is intentionally tiny because the focus is unwinding across object/DSO boundaries.

## `sources/binutils-gdb/gold/testsuite/exception_test_1.cc`
Implements `t1()` which calls `f1()` inside a `try` and returns true only if the exception is caught before `i` is set to `1`. This is the catcher side of the cross-boundary exception test.

## `sources/binutils-gdb/gold/testsuite/exception_test_2.cc`
Implements `f1()` as `throw 0;`. It is the thrower side, meant to live in different linkage arrangements from the catcher.

## `sources/binutils-gdb/gold/testsuite/exception_test_main.cc`
Simple `main()` asserting `t1()`. Its role is to drive the exception-crossing scenarios assembled from the other two files.

## `sources/binutils-gdb/gold/testsuite/exclude_libs_test.c`
Main program calling `lib1_default`, `lib2_default`, and `lib3_default`. It exists only to pull archive members into the link so visibility changes from `--exclude-libs` can be observed in the final symbol table.

## `sources/binutils-gdb/gold/testsuite/exclude_libs_test.sh`
Checks final symbol visibilities for functions from three library inputs, ensuring some are hidden and others remain default/protected. It is a precise symbol-table oracle for `--exclude-libs`.

## `sources/binutils-gdb/gold/testsuite/exclude_libs_test_1.c`
Library source defining `lib1_*` symbols with all four visibility classes and `lib1_ref()` calling `lib2_default()`. It provides one archive’s symbols and a cross-library reference that may affect inclusion.

## `sources/binutils-gdb/gold/testsuite/exclude_libs_test_2.c`
Defines `lib2_*` with default/hidden/internal/protected visibilities. Its symbols are expected to remain largely unmodified in the checker, making it the control group.

## `sources/binutils-gdb/gold/testsuite/exclude_libs_test_3.c`
Defines `lib3_*` with the same four visibility classes. It is another archive subject to hiding rules, complementing `lib1_*`.

## `sources/binutils-gdb/gold/testsuite/export_dynamic_plugin.cc`
Minimal program with `foo()` and `main()`, used for plugin-related export-dynamic testing. By itself it is unremarkable; its value is as a simple symbol source under plugin/LTO-enabled links.

## `sources/binutils-gdb/gold/testsuite/file_in_many_sections.c`
Includes generated `many_sections_define.h`, which presumably places tens of thousands of variables into unique sections, then defines trivial `main`. The visible file’s role is to stress section-count handling and `STT_FILE` behavior beyond 64K sections; the real data is external and not inferable here.

## `sources/binutils-gdb/gold/testsuite/file_in_many_sections_test.sh`
Very small checker that greps output for `file_in_many_sections.c`. Despite the stale comment about `.text.hot` grouping, the actual visible behavior tested is simply that the file symbol/name survives in output.

## `sources/binutils-gdb/gold/testsuite/final_layout.cc`
Simple source with globals `global_vara/b/c` and functions `foo/bar/baz/main`, intended to create orderable `.text` and `.data` contributions. It is purely a section-ordering input for `--section-ordering-file`/`--final-layout`.

## `sources/binutils-gdb/gold/testsuite/final_layout.sh`
Uses `awk` to assert relative order of symbols/functions in `final_layout.stdout`: `bar` before `baz` before `foo`, and `global_varb` before `global_vara` before `global_varc`. It is a positional-layout oracle rather than a semantic test.

## `sources/binutils-gdb/gold/testsuite/gc_comdat_test.sh`
Checks that certain strings/symbols do not appear in `gc_comdat_test.stdout`, proving kept COMDATs can still have garbage-collected members. It pairs with the two template files below and is specifically about COMDAT plus `--gc-sections` interaction.

## `sources/binutils-gdb/gold/testsuite/gc_comdat_test_1.cc`
Defines template `GetMax`, function `bar()` using it, and trivial `main()`. The comment says the kept COMDAT function for `GetMax` is garbage here, so this TU supplies a discardable instantiation/use pattern.

## `sources/binutils-gdb/gold/testsuite/gc_comdat_test_2.cc`
Defines the same template `GetMax` and function `foo()` using it. Together with `_1.cc`, it creates duplicate COMDAT/template material so the linker can keep one copy while still discarding unreachable pieces.

## `sources/binutils-gdb/gold/testsuite/gc_dynamic_list_test.c`
Defines `keep()` and a trivial `main()`, with the explicit goal that `keep` survive garbage collection because it is named in a `--dynamic-list` script. It is a minimal reachability test: no ordinary code references keep the symbol alive.
