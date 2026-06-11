## `sources/llvm-project/llvm/test/DebugInfo/X86/symbolize_function_start_v5.s`
Purpose: regression test for DWARF v5 split-DWARF symbolization at function start addresses. Key pieces are the hand-built skeleton CU, split `.debug_info.dwo`, `.debug_addr`, and line table for `f1`; it depends on `llvm-mc`, `llvm-symbolizer`, and `llvm-dwarfdump` agreeing that address `0x0` maps to `test.c` line-start metadata. Risk/study note: this is brittle by design because offsets, abbrev layouts, and DWARF forms are manually encoded.

## `sources/llvm-project/llvm/test/DebugInfo/X86/unsupported-opcode_operands_table-debug-macro-v5.s`
Purpose: negative test for `.debug_macro` v5 parsing when the `opcode_operands_table` flag is set. The only important configuration is the section header flag byte `4`; integration is through `llvm-dwarfdump -debug-macro` error reporting. Risk: very narrow coverage, but useful for guarding unsupported-header diagnostics.

## `sources/llvm-project/llvm/test/DebugInfo/XCOFF/lit.local.cfg`
Purpose: target gate for XCOFF debug-info tests. It marks the directory unsupported unless `"PowerPC"` is present in `config.root.targets`, so the suite only runs where the backend exists.

## `sources/llvm-project/llvm/test/DebugInfo/XCore/lit.local.cfg`
Purpose: target gate for XCore debug-info tests. Dependency is only lit config state; integration role is preventing false failures on builds without XCore.

## `sources/llvm-project/llvm/test/DebugInfo/assignment-tracking/AArch64/lit.local.cfg`
Purpose: per-directory AArch64 gate for assignment-tracking tests. It relies on `config.root.targets` and keeps the test subset architecture-specific.

## `sources/llvm-project/llvm/test/DebugInfo/assignment-tracking/X86/lit.local.cfg`
Purpose: per-directory X86 gate for assignment-tracking tests. This is pure lit configuration with no runtime logic.

## `sources/llvm-project/llvm/test/DebugInfo/dwarfdump-dwp-str-offsets-64.yaml`
Purpose: synthetic `.dwp` fixture proving `llvm-dwarfdump` can read a DWARF32 split CU whose `.debug_str_offsets.dwo` contribution is DWARF64. Important symbols/config are the explicit ELF sections, the DWO abbrev/info payloads, and the 64-bit offset table contents; integration is via `yaml2obj` plus `--debug-str-offsets --debug-info`. Risk: highly format-sensitive, but it documents mixed-format split-DWARF expectations well.

## `sources/llvm-project/llvm/test/DebugInfo/implicit-const-test2.s`
Purpose: regression test for `DW_FORM_implicit_const` dumping. The hand-authored abbrev assigns `DW_AT_language` an implicit constant `0x1d` (`DW_LANG_C11`), and the test checks both verbose abbrev output and decoded DIE output. Risk: minimal executable content, so the interesting logic is entirely in manual DWARF section structure.

## `sources/llvm-project/llvm/test/DebugInfo/invalid-inlined-subroutine.s`
Purpose: malformed-DWARF robustness test for `llvm-symbolizer`. It intentionally encodes a top-level DIE as `DW_TAG_inlined_subroutine` instead of `DW_TAG_subprogram`, while keeping line info for `main`; integration checks that symbolization still resolves to `main` and the correct source location. Study note: good example of tests that validate tolerant consumers rather than valid producers.

## `sources/llvm-project/llvm/test/DebugInfo/llvm-symbolizer-bbsections-test.s`
Purpose: stress test for symbolization across reordered basic-block sections. Important symbols are `main.__part.N` fragments, `_Z1fi/_Z1gi/_Z1hi`, and the range lists in `.debug_ranges` that stitch the discontiguous `main` back together; integration is `llvm-symbolizer` on addresses landing in different fragments. Risk: hand-reordered text plus manual ranges makes this sensitive to address math, but that is exactly what it is guarding.

## `sources/llvm-project/llvm/test/DebugInfo/symbolize-absolute-path-in-debug-line.s`
Purpose: verify absolute file paths embedded directly in `.debug_line` are preserved and not recomposed incorrectly. The custom line-table header injects `FILEPATH` into the filename table at assembly time, and the CU/subprogram DWARF is just enough for symbolizer context. Risk: line-table bytes are handwritten, so header-length and opcode details are easy failure points.

## `sources/llvm-project/llvm/test/DebugInfo/symbolize-demangling-mingw32.s`
Purpose: demangling coverage for MinGW32 symbol names and calling-convention decorations. It defines raw COFF-style symbol spellings for C, C++, stdcall, fastcall, vectorcall, and Rust, then checks `llvm-symbolizer` normalizes them to user-facing names and line locations. Integration role: exercises symbolizer’s demangler selection on Windows GNU ABI names rather than DWARF-heavy paths.

## `sources/llvm-project/llvm/test/DebugInfo/symbolize-demangling.s`
Purpose: basic ELF-side demangling test for C++, plain C, and Rust. Important symbols are `_Z1fv`, `g`, `baz`, and `_RNvC1x1y`; dependency is mostly the assembler’s generated line info via `-g`. Study note: this is the small baseline that complements the more decorated MinGW variant.

## `sources/llvm-project/llvm/test/DebugInfo/symbolize-directory.s`
Purpose: verify DWARF v5 `.file` directory entries are surfaced correctly by symbolizer. The key configuration is `.file 0 "/home" "0.cc"` and `.file 1 "/tmp" "1.cc"` plus a minimal CU with `DW_AT_stmt_list`; integration checks that addresses in two NOPs resolve to fully qualified paths. Risk: section comments contain a typo (`DW_FROM_sec_offset`) but encoded bytes are what matter.

## `sources/llvm-project/llvm/test/DebugInfo/symbolize-paths.s`
Purpose: path-composition regression test for absolute vs relative include directories in line tables. The important behavior is that `/absolute/1.cc` stays absolute, while `relative/2.cc` is prefixed with CU `DW_AT_comp_dir` `/comp_dir`; it runs under DWARF v4 and v5. Study note: this isolates path canonicalization logic from function-name lookup by forcing `--functions=none`.

## `sources/llvm-project/llvm/test/DebugInfo/symbolize-shared-abbrev.s`
Purpose: prove multiple CUs in one object can share a single `.debug_abbrev` section, including non-identical abbrev layouts at different offsets. Important symbols are `foo` and `bar`, with two CUs referencing abbrev codes `1/2` and `3/4` respectively; integration is `llvm-symbolizer` across both address ranges. Risk: useful for LTO-like layouts where abbrev tables are reused but not trivial.

## `sources/llvm-project/llvm/test/Examples/IRTransforms/lit.local.cfg`
Purpose: example-test gate requiring plugin support. If `config.has_plugins` is false, the directory is skipped.

## `sources/llvm-project/llvm/test/Examples/Kaleidoscope/lit.local.cfg`
Purpose: environment filter for Kaleidoscope example tests. It excludes non-X86, RISC-V, Sparc, Hexagon, and cross-compilation setups, reflecting runtime and soft-float limitations rather than source-level behavior.

## `sources/llvm-project/llvm/test/Examples/OrcV2Examples/Inputs/argc_sub1.c`
Purpose: tiny input program for ORC v2 example tests. It exposes `sub1(int)` and `main(int,char**)` returning `sub1(argc)`, so integration is likely simple JIT/execution plumbing rather than algorithmic logic.

## `sources/llvm-project/llvm/test/Examples/OrcV2Examples/lit.local.cfg`
Purpose: ORC v2 example gate matching runtime expectations. It requires X86, excludes Sparc/Hexagon, and refuses cross-compilation environments by checking the `native` feature.

## `sources/llvm-project/llvm/test/Examples/lit.local.cfg`
Purpose: top-level gate for LLVM example tests. It disables examples on unsupported platforms or when examples were not included in the build, and excludes `Inputs` directories from test discovery.

## `sources/llvm-project/llvm/test/ExecutionEngine/Interpreter/lit.local.cfg`
Purpose: skip Interpreter tests when foreign-function-interface support is absent. Dependency is `config.enable_ffi`; integration role is preventing interpreter tests that require external calls from running in unsuitable builds.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/ELF_data_alignment.s`
Purpose: AArch32 JITLink data-layout test for unaligned consecutive string objects in `.rodata`. Important symbols are `Lstr.H1/H2/H3`, checked both in object bytes and JIT memory reads; integration covers `llvm-objdump`, JITLink graph dumps, and `jitlink-check`. Risk: this catches silent misalignment/load-width bugs in block/symbol slicing.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/ELF_relocations_arm.s`
Purpose: verifies core ARM-state branch relocations across ARM and Thumb targets. Key symbols are `call_site_a2a`, `call_site_a2t`, `jump24_site`, and their targets; dependencies are `R_ARM_CALL` and `R_ARM_JUMP24` encoding plus operand decoding in `jitlink-check`. Study note: it explicitly covers interworking by calling a Thumb target from ARM code.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/ELF_relocations_armv7plus.s`
Purpose: focused test for ARMv7+ `movw/movt` absolute relocations. The main symbols are `movw`, `movt`, and synthetic external `data_symbol`; integration checks low/high 16-bit extraction through operand decoders. Risk: operand indices matter because implicit predicate operands shift decoder positions.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/ELF_relocations_data.s`
Purpose: broad ELF data-relocation suite for AArch32, covering absolute, relative, GOT_PREL, TARGET1, and `.ARM.exidx`/`PREL31`. Important symbols are `abs32`, `rel32`, `target1_abs32`, `got_prel`, `prel31`, and external `target`; integration role is validating both raw memory contents and special unwind-section semantics. Study note: this is one of the denser ABI tests because it mixes ordinary data fixups with ARM EH metadata.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/ELF_relocations_thumbv6m.s`
Purpose: Thumb-only pre-v7 branch relocation test. It checks `R_ARM_THM_CALL` on `call_site` to `call_target_thumb`, across `thumbv6m`, `thumbv7m`, and `thumbv7` assemblings, ensuring JITLink interprets Thumb BL operands correctly.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/ELF_relocations_thumbv7a.s`
Purpose: mixed Arm/Thumb interworking test in Thumb state. `call_site` is Thumb code branching to ARM `call_target_arm`; the interesting dependency is `R_ARM_THM_CALL` plus mode-switch semantics encoded in the target address.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/ELF_relocations_thumbv7m.s`
Purpose: v7 Thumb relocation suite covering branch, MOVW/MOVT absolute, and MOVW/MOVT PC-relative forms. Important symbols are `jump24_site`, `movw`, `movt`, `movw_prel`, and `movt_prel`, all checked via decoded immediates against synthetic `ext_func/ext_data`. Risk: this is sensitive to Thumb operand indexing and split-immediate encoding.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/ELF_stubs_arm.s`
Purpose: validates ARM-state branch-range extension stubs for external calls/jumps. `test_arm_jump` and `test_arm_call` both target external `ext`, and `jitlink-check` asserts branches land on generated stub addresses rather than directly on the external. Integration role: covers stub generation policy, not just relocation patching.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/ELF_stubs_multi.s`
Purpose: proves a single external symbol may require multiple stub variants. `test_stub_thumb` and `test_stub_arm` both branch to `ext` from different instruction sets, and checks use `stub_addr(..., thumb)` vs `stub_addr(..., arm)`. Study note: this guards against overly aggressive stub deduplication.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/ELF_stubs_thumb.s`
Purpose: Thumb-side stub generation regression. `test_external_call` and `test_external_jump` both branch to external `ext`, and the checks confirm generated stubs are the actual branch targets for BL and B encodings.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/ELF_thumbv7_printf.s`
Purpose: symbol-table classification test for Thumb entry points and external ARM functions. The main symbol is Thumb `main`, which calls absolute `printf`; integration checks `-show-entry-es` output marks `main` callable with odd address bit and treats `printf` as ready data at an even address. Risk: this is about symbol semantics in JITDylib output, not execution.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/lit.local.cfg`
Purpose: AArch32 JITLink target gate. It requires `"ARM"` in `config.root.targets`.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/ELF_R_AARCH64_ABS32.yaml`
Purpose: success/failure test for `R_AARCH64_ABS32` range checking. The YAML builds a tiny relocatable ELF with one `R_AARCH64_ABS32` against symbol `x`; integration checks both correct low-32-bit application and correct out-of-range error text. Study note: useful ABI boundary test because it exercises diagnostic quality as well as relocation logic.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/ELF_ehframe.s`
Purpose: debug-only test that `.eh_frame` is split into CIE/FDE records and edges are fixed up correctly on ELF/AArch64. Important symbols are `main` and `dup`, each with `.cfi_*` state and throwing-call sequences; integration depends on `-debug-only=jitlink` trace text rather than execution. Risk: debug-log tests can be churn-prone if wording changes.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/ELF_minimal.s`
Purpose: smoke test that a minimal PIC AArch64 ELF object links under JITLink. The code is simple `sub1` plus `main` calling it, so the integration value is end-to-end object ingestion rather than edge-case relocation coverage.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/ELF_relocations.s`
Purpose: comprehensive AArch64 ELF relocation suite. It covers local branches, ADR/ADRP/ADD forms, GOT and stub generation for externals, load/store low-12 relocations, MOVZ/MOVK absolute chunks, ABS64 pointers, and conditional/test branches using `named_data`, `named_func`, `external_data`, and `external_func`. Risk/study note: this file is effectively a relocation catalog and is valuable for mapping JITLink edge kinds to ISA encodings.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/ELF_section_start_and_stop_symbols.s`
Purpose: tests ELF auto-generated `__start_<section>` / `__stop_<section>` symbol handling. The custom section object `x` is bracketed by global pointers `y` and `z`, and `jitlink-check` asserts stop-start distance equals 4 bytes. Integration role: verifies linker-synthesized section boundary symbols resolve inside JITLink.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/ELF_zero_sized_symbols_with_show_addrs.s`
Purpose: regression test that `-show-addrs` handles zero-sized symbols gracefully. The only interesting symbol is `main` with `.size main, 0`; integration checks the reporting path rather than relocation behavior.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/Inputs/MachO_common_x_and_addr_getter.s`
Purpose: Mach-O helper input that defines common symbol `_x` and function `_getXAddr` loading its GOT address. It is consumed by multi-file tests for common-vs-strong symbol resolution.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/Inputs/MachO_main_ret_foo.s`
Purpose: minimal Mach-O input with `_main` loading `_foo` via GOTPAGE/GOTPAGEOFF and returning it. It exists as a reusable fixture for Mach-O/AArch64 linking scenarios.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/Inputs/MachO_strong_x_and_addr_getter.s`
Purpose: companion fixture defining strong `_x` in `__DATA,__data` and `_getXAddr` via PAGE/PAGEOFF addressing. Integration role: lets tests distinguish strong-definition override behavior from common-symbol behavior.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/Inputs/x-0.s`
Purpose: tiny Mach-O data fixture defining global `x = 0`. It is used in universal-archive slice-selection tests.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/Inputs/x-1.s`
Purpose: same as `x-0.s`, but `x = 1`. The pair lets tests identify which archive slice was linked.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_common_symbol_x_multiple_defs.s`
Purpose: verifies common symbol coalescing and strong-definition override in Mach-O JITLink. It links `_main` against helper objects containing common or strong `_x`, checks that multiple common defs do not error, and then asserts strong `_x` wins with value `42`. Study note: important for Mach-O symbol-resolution policy, not just relocation correctness.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_compact_unwind.s`
Purpose: debug-log test for splitting `__LD,__compact_unwind`. The single `_main` with `.cfi_startproc/.cfi_endproc` is enough to make the section, and integration checks the compact-unwind splitter updates references to `_main`.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_ehframe.s`
Purpose: Mach-O `.eh_frame` splitting test with LSDA and personality references. The throwing `_main` builds `__TEXT,__eh_frame` and `__TEXT,__gcc_except_tab`; integration validates JITLink’s record splitting, FDE-to-CIE edges, PC-begin edges, LSDA edges, and keep-alive behavior. Risk: dense unwind metadata makes this a high-signal regression fixture.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_ptrauth-globals.s`
Purpose: runtime ptrauth verification for eight different global-pointer signing modes on arm64e. Important symbols are `_p1`..`_p8` and backing globals `_a`..`_h`; `_main` authenticates each pointer using IA/DA keys, address diversity, and fixed discriminators. Integration role: this is one of the few execution-required tests because correctness is validated by hardware authentication, not static bits alone.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_ptrauth-null-global.s`
Purpose: ensures ptrauth lowering preserves null weak-import pointers. `_p` is initialized from weak `_f@AUTH(...)`, and `_main` returns whether the pointer is non-null; correct behavior is zero. Risk: protects against signing passes turning null weak references into non-null junk.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_ptrauth_dependencies.s`
Purpose: dependency-tracking regression for ptrauth edges. `_main` is a data symbol containing `_foo@AUTH(...)`, and the debug-only ORC output must still show `_main` depending on `_foo` after edge lowering.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_ptrauth_noalloc_sections.yaml`
Purpose: negative test that ptrauth edges in noalloc sections are not lowered into signing code. The YAML Mach-O puts an authenticated pointer relocation in `__DWARF,__debug_stuff`, and integration expects an `unsupported edge kind Pointer64Authenticated` error instead of unsafe linker-memory mutation. Study note: this guards a correctness/safety boundary in in-process JITs.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_relocations.s`
Purpose: large Mach-O/AArch64 relocation suite covering local/external branches, GOTPAGE/GOTPAGEOFF, PAGE21/PAGEOFF12, unsigned pointers, subtractor relocations, alt-entry expressions, `@got - .`, no-dead-strip, zero-fill, and section alignment. Important symbols include `named_func`, `named_data`, the many `test_*` relocation sites, and anonymous labels in `__DATA`; integration is entirely via `jitlink-check` expressions. Risk/study note: this file is the Mach-O analogue of the ELF relocation catalog and encodes many atom-level semantics.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_section_start_and_stop_symbols.s`
Purpose: Mach-O section-boundary symbol test using `section$start$...` and `section$end$...`. `_y` and `_z` capture the start/end of `__DATA,__custom_section`, and the check asserts the span equals the 4-byte `_x` payload.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_stub_to_got_distance_stress_test.s`
Purpose: stress test for stub-to-GOT distance overflows on Mach-O AArch64. The huge common `_empty_space` forces segment separation beyond `2^20`, so the test protects LDR-literal relocation handling in stub generation without needing explicit `jitlink-check` formulas.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_subtractor_single_block.yaml`
Purpose: synthetic Mach-O ensuring `ARM64_RELOC_SUBTRACTOR` works when fixup and target reside in the same block, notably inside `__eh_frame`. Important configuration is the explicit relocation table across `__text`, exception tables, `__eh_frame`, and `__compact_unwind`; integration is a no-error JITLink load. Risk: YAML is dense, but it isolates a subtle block-local subtraction case.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_universal_slice_selection.s`
Purpose: verifies universal archive slice selection prefers the arm64e slice when linking an arm64e object. `_main` references `x` through pointer `p`, while helper archives provide `x=1` for arm64 and `x=0` for arm64e; the check confirms `x=0`. Integration role: archive/slice resolution, not relocation encoding.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/lit.local.cfg`
Purpose: AArch64 JITLink gate. It marks the directory unsupported unless `"AArch64"` is a configured target.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Generic/Inputs/MachO_Universal_libFoo_dylib.yaml`
Purpose: reusable fat Mach-O dylib fixture with x86-64 and arm64e slices, each exporting `_foo`. Important configuration is the fat header plus two fully described Mach-O slices and export tries; integration is with tests that need deterministic universal-library selection behavior.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_b22_pcrel.s`
Purpose: verifies Hexagon `R_HEX_B22_PCREL` call encoding. `main` calls `foo`, and checks inspect how the PC-relative delta is split across instruction bitfields. Study note: good minimal specimen for Hexagon’s non-contiguous fixup masks.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_combined.s`
Purpose: mixed-workload Hexagon regression covering many relocation classes in one object. Key symbols are `main`, `leaf`, `helper`, `plt_call`, `ext_call`, `hi_insn`, `lo_insn`, and `data_val`; integration ensures extenders, duplexes, branches, PLT-style calls, and hi/lo address materialization all coexist correctly. Risk: broad but intentionally realistic, so failures may indicate interaction bugs rather than single-edge issues.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_compound.s`
Purpose: tests relocation pairs for compound compare-and-jump instructions. `main` emits extended compare/jump forms targeting `helper`, and checks validate `R_HEX_B32_PCREL_X + R_HEX_B9_PCREL_X` bit placement.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_cond_branch.s`
Purpose: verifies extended conditional-branch relocation pairs. The important symbols are `main` and `helper`, with `jitlink-check` separately asserting extender bits and low branch bits for `R_HEX_B32_PCREL_X + R_HEX_B15_PCREL_X`.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_const_extender.s`
Purpose: focused test for constant extenders on extended calls and extended loads. `main` calls `##far_func` and loads `##far_data`; integration checks `B32_PCREL_X`, `B22_PCREL_X`, and `Word32_6_X` encoding across paired words.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_data_relocations.s`
Purpose: data relocation smoke test for `R_HEX_32`. The only interesting payload is `ptr_to_fn: .word target_fn`, so integration value is confirming pointer relocation in `.data` rather than instruction fixups.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_duplex.s`
Purpose: exercises duplex-instruction relocation masks, especially special `isDuplex()` handling. `main` uses a duplex jump to `helper`, and `helper` uses a duplex add with `##data_sym`; integration covers both PC-relative and absolute extender paths.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_hilo16.s`
Purpose: checks `R_HEX_HI16` and `R_HEX_LO16` encoding. `main` materializes `target` through `r0.h = #hi(target)` and `r0.l = #lo(target)`, and the checks inspect both low 14-bit and top 2-bit portions.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_loop.s`
Purpose: verifies hardware-loop relocation pairs. `main` encodes `loop0(loop_body, #10)`, and `jitlink-check` asserts the extender fields for `R_HEX_B32_PCREL_X + R_HEX_B7_PCREL_X`.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_mem_relocs.s`
Purpose: broad Hexagon test for memory, compare, PC-relative add, PC-relative data, and GD_PLT call relocations. Important symbols are `main`, `memb_ext`, `cond_ext`, `pcrel_ext`, `gdplt_call`, `helper`, and `data_val`; integration checks several fixup mask widths. Study note: it is especially useful for understanding how extenders pair with many different instruction classes.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_minimal.s`
Purpose: bare minimum Hexagon ELF/JITLink smoke test. It asserts that a single `jumpr r31` instruction survives linking unchanged.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_noext_branch.s`
Purpose: verifies non-extended Hexagon branch relocations when assembler relaxation is suppressed with explicit `#target` syntax. `main` covers B15, B13, B9, and B7-style branches to `helper`; integration checks only the largest contiguous field runs, matching the relocation masks’ fragmented layout.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_packet.s`
Purpose: packet-oriented Hexagon test mixing extended immediate load, HI16/LO16, and plain call relocations. Important symbols are `main`, `helper`, `hi_insn`, `lo_insn`, `call_insn`, `data1`, and `data2`; integration ensures packet boundaries do not break fixup application.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_plt.s`
Purpose: validates that Hexagon PLT and GD_PLT relocation variants are lowered to direct branch-style edges in JITLink. `main` calls `helper@PLT` and `##helper@GDPLT`, with checks on both plain and extended call encodings.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/lit.local.cfg`
Purpose: Hexagon JITLink target gate. It skips the directory unless `"Hexagon"` is available.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/LoongArch/ELF_loongarch32_relocations.s`
Purpose: comprehensive LoongArch32 relocation suite. It covers B26, PCADD/PCALA HI20+LO12 pairs, external-call stubs and GOT entries, GOT PCADD/PC pairs, CALL30, and B16/B21 branches using `named_data`, `local_func`, and synthetic externals. Study note: this is the primary map from LoongArch ELF relocation names to expected immediate semantics in JITLink.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/LoongArch/ELF_loongarch64_ehframe.s`
Purpose: debug-only `.eh_frame` splitting test for LoongArch64. `main` and `dup` both throw exceptions with `.cfi_*` annotations, and integration checks CIE/FDE discovery plus keep-alive edges in the debug trace. Risk: note the duplicated `.type main,@function` around `dup`; the test relies on emitted object behavior, not source elegance.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/LoongArch/ELF_loongarch64_relocations.s`
Purpose: LoongArch64 relocation coverage matching the 32-bit file but with 64-bit load/call forms and `CALL36`. Important symbols are `test_external_call36`, `test_gotpage_external`, `local_func_call36`, and `named_data`; integration is via operand decoding and GOT/stub checks.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/LoongArch/ELF_relax_align.s`
Purpose: tests `R_LARCH_ALIGN` handling under relaxation. Symbols `align4` through `alignmax8` are positioned by `.align` directives with and without max-fill limits, and `jitlink-check` validates both final addresses and inserted NOP encodings. Study note: this is about linker relaxation changing layout, not relocation arithmetic alone.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/LoongArch/ELF_reloc_addsub.s`
Purpose: exercises LoongArch additive/subtractive relocation composition, including `R_LARCH_ADD6/SUB6` and ULEB128 encodings. `named_data` and `leb_data` store differences between `.L0` and `.L1` in multiple widths; integration checks final encoded values after relocation math. Risk: especially useful for non-instruction relocations and relocations into variable-length encodings.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/LoongArch/lit.local.cfg`
Purpose: LoongArch JITLink target gate. It only depends on `config.root.targets`.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_abs_reloc.s`
Purpose: verifies RISC-V absolute HI20/LO12 relocation pairs against an external symbol. `test_abs_rel` uses `lui` plus `lw/sw %lo(external_data)`, and checks validate split absolute-address materialization.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_branch.s`
Purpose: tests `R_RISCV_BRANCH` encoding for positive and negative offsets. `test_branch` emits two `bge` instructions to synthetic external functions placed on either side of the site, which makes it a targeted branch-immediate sign/bitfield test.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_ehframe.s`
Purpose: debug-only `.eh_frame` splitting test for both riscv32 and riscv64. `main` and `dup` throw exceptions with `.cfi_*` metadata, and the integration checks the same CIE/FDE processing pipeline used on other ELF targets.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_jal.s`
Purpose: single-relocation test for `R_RISCV_JAL`. `test_jal` jumps to `external_func`, and the check inspects the 20-bit J-type immediate field after fixup.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_pc_indirect.s`
Purpose: PIC/small-model relocation suite for RISC-V. It covers `%pcrel_hi/%pcrel_lo`, store-form LO12, manual `R_RISCV_CALL`, and `R_RISCV_CALL_PLT` against `internal_func`, showing how JITLink patches AUIPC/JALR pairs. Study note: good reference for RISC-V paired-relocation semantics.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_pc_relative.s`
Purpose: validates `R_RISCV_32_PCREL` written into data in a text section. The `.reloc foo, R_RISCV_32_PCREL, foo+4` on function `foo` should produce the literal `0x4`, making this a minimal PC-relative data fixup test.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_relax_align.s`
Purpose: checks `R_RISCV_ALIGN` handling without compressed instructions. `align4/8/16/32` rely on `.balign`, and the checks verify both final symbol placement and inserted 32-bit NOPs after call relaxation/layout. Integration role: linker relaxation plus padding policy.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_relax_align_rvc.s`
Purpose: compressed-instruction variant of the alignment test. `main`, `align2/4/8/16` use `jump` that can relax to `c.j`, and the checks validate mixed 16-bit `c.nop` and 32-bit `nop` fill behavior under RVC/Zca.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_relax_call.s`
Purpose: large relaxation regression for non-RVC RISC-V calls and jumps. Important symbols `main`..`p` are deliberately spaced around relaxation boundaries so some `call/jump` sites relax to `jal` while others stay as AUIPC/JALR pairs; integration checks both pre-fixup graph edges and final instruction encodings. Risk/study note: this is a layout-sensitive test that documents iterative relaxation behavior well.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_relax_call_boundary.s`
Purpose: boundary-case test for multi-iteration RVC call relaxation. `main/f` and `g/h` are arranged so `tail` instructions only fit into `c.j` after earlier relaxations shrink the layout. Integration role: catches fixed-point iteration bugs in the relaxer.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_relax_call_rvc.s`
Purpose: RVC-enabled counterpart to `ELF_relax_call.s`, including RV32-only `c.jal` behavior. It checks graph edges, final code sizes, and final encodings for symbols `main`..`p`, distinguishing RV32 and RV64 outcomes. Study note: this is one of the clearest executable specs for JITLink’s RVC relaxation rules.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_relax_nonrelaxable.s`
Purpose: verifies offset adjustment for non-relaxable edges when earlier relaxable edges shrink the block. `nonrelaxable` holds a `beq` after a relaxable `call f`; the check ensures the branch still points at `nonrelaxable_target` after layout changes.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_reloc_add.s`
Purpose: tests additive/subtractive relocations into fixed-width data fields on RISC-V. `named_data` stores `.L1 - .L0` in 64/32/16/8-bit slots plus an `R_RISCV_SUB6` adjustment, and `main` references the symbol to keep the section live. Risk: small but important for relocation composition outside instructions.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_reloc_set.s`
Purpose: validates `R_RISCV_SET32/16/8/6` relocations. Object `foo` is backpatched with its own address in multiple widths, making this a direct test of “set immediate data to symbol value” relocation behavior.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_reloc_uleb128.s`
Purpose: checks ULEB128 relocation composition using `R_RISCV_SET_ULEB128` and `R_RISCV_SUB_ULEB128`. The ULEB payload following two NOPs should encode `foo+129 - (foo+1) = 0x180`, and `jitlink-check` confirms that final byte sequence.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_riscv32_got_plt_reloc.s`
Purpose: riscv32 GOT and PLT relocation test. `test_got` uses `%got_pcrel_hi` plus `%pcrel_lo` against `external_data`, and `test_plt` calls `external_func@plt`; integration checks both immediate encodings and generated GOT/stub contents.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_riscv64_got_plt_reloc.s`
Purpose: riscv64 version of the GOT/PLT test, run with and without relaxation. The structure mirrors the 32-bit file but uses `ld` and 64-bit GOT entry checks, so it also guards relaxer interaction with GOT/PLT sequences.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/ELF_rvc.s`
Purpose: direct encoding test for compressed branch and jump relocations. `test_rvc_branch` and `test_rvc_jump` contain forward and backward `c.beqz/c.bnez/c.j` cases, and the checks assert exact 16-bit encodings after relocation.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/anonymous_symbol.s`
Purpose: debug-log regression showing anonymous ELF symbols created during object emission are still represented in the link graph. The `.cfi_*` directives force extra sections/symbols, and the test checks creation of a graph symbol for `.L0` alongside `main`.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/RISCV/lit.local.cfg`
Purpose: RISC-V JITLink target gate. It skips the directory unless `"RISCV"` is configured.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/lit.local.cfg`
Purpose: top-level JITLink platform filter. It disables the whole JITLink test subtree on AIX.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/ppc64/ELF_ppc64_ehframe.s`
Purpose: debug-only `.eh_frame` splitting test for PPC64 big- and little-endian. `main` includes TOC setup, exception-throwing calls, and `.cfi_*` annotations; integration checks CIE/FDE processing and PC-begin edge handling in the trace. Study note: PPC64 tests also implicitly stress TOC-aware function prologues.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/ppc64/ELF_ppc64_relocations.s`
Purpose: very broad PPC64 ELF relocation suite spanning TOC-relative addressing, REL24 call stubs, NOTOC stubs, PCREL34, ADDR14/16/64, REL16, GOT PCREL34, and TLSGD PCREL34. Important symbols include `test_rel16`, `test_tocrel16`, `test_external_call`, `test_external_call_notoc`, `reloc_pcrel34`, `reloc_addr16`, `reloc_got_pcrel34`, and external synthetic addresses. Risk/study note: this is the PPC64 ABI reference test and its TOC/stub assumptions are easy to break with calling-convention changes.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/ppc64/Inputs/external_weak.s`
Purpose: input fixture defining weak function `foo` returning `1`. It is consumed by the multi-object weak-resolution test.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/ppc64/Inputs/external_weak_main.s`
Purpose: companion fixture defining weak `foo` returning `0` plus `main` that calls `foo` using PPC64 TOC prologue conventions. Integration role: creates a collision where both linked files weakly define `foo`.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/ppc64/Inputs/ppc64_elf_module_b.s`
Purpose: fixture for multi-module PPC64 ELF tests involving global and local entry points with separate TOCs. Key symbols are `foo`, `foo_gep`, and `foo_lep`; study note: this is specifically about the ABI distinction between global entry points and local entry points.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/ppc64/Inputs/rel24-non-zero-addend.yaml`
Purpose: synthetic ELF fixture for PPC64 `REL24` and related relocations with non-zero addends, plus `.eh_frame` references. Important configuration is the explicit relocation tables in `.rela.text`, `.rela.text.startup`, `.rela.toc`, and `.rela.eh_frame`; integration is via YAML-based object construction for corner cases normal assembly would not isolate cleanly.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/ppc64/external_weak.s`
Purpose: debug-only test for PPC64 weak-symbol resolution across two linked objects. It assembles the two input fixtures and checks that the call from `external_weak_main.o` to `foo` is modeled as an external TOC-restoring branch to the chosen definition. Risk: validates graph construction and symbol-resolution semantics more than codegen.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/ppc64/lit.local.cfg`
Purpose: PPC64 JITLink target gate. It requires `'PowerPC'` in `config.root.targets`.
