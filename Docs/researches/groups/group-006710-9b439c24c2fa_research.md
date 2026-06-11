## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/ppc64/ppc64-relocs.s`
Purpose: broad PPC64 ELF/JITLink smoke test covering TOC-based data access, local/external calls, `@notoc`, PC-relative string materialization, branch-rel14, and many halfword relocation kinds. Key symbols are `id`, `id1`, `test_reference_*`, `test_*_call`, `bar`, `foobar`, `reloc_addr14`, `reloc_half16`, plus TOC entries `.LC0/.LC1` and local/global data `.L.str` / `local_var`; `LE` switches endianness-sensitive `.reloc` offsets. Dependencies are absolute externals supplied on the command line (`external_var`, `puts`, `foo`, `low_addr`). Integration role: regression coverage for PPC64 JITLink fixup decoding across ABIv2 TOC setup, PLT stub generation, and endian-sensitive fixup placement; risk is that it is mostly a load/no-crash smoke test, so many relocation families are not value-checked with `-check`.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/ppc64/ppc64_elf.s`
Purpose: verifies PPC64 ELF function-call handling when crossing TOC domains. `bar` uses explicit TOC recovery via `.Lfunc_toc0`, calls external `foo`, and `jitlink-check` asserts both the synthesized GOT entry contents and that the call relocates to a stub rather than directly to `foo`. Dependency is `Inputs/ppc64_elf_module_b.s`, which exposes `foo_gep`; integration role is checking that JITLink resolves global-entry-point calls correctly. Risk/study note: the test is narrowly about call-stub/GOT behavior, not full callee semantics.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/ppc64/ppc64_reloc.s`
Purpose: checks PPC64 branch relocation semantics, specifically that `bl` retains LK=1 and `b` retains LK=0 after JITLink fixup. `func` sets up TOC/ABIv2 state, calls external `foo` with both branch forms, and the checks read instruction bits directly. Dependency is the extra PPC64 module providing `foo`; integration role is validating opcode-bit preservation during relocation. Risk: no branch-target value check beyond opcode flag semantics.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/ppc64/ppc64le-no-relocs.s`
Purpose: minimal “no relocations at all” PPC64LE load test. Only `main` exists and immediately returns. Integration role: ensures JITLink can graphify and load a trivial PPC64LE object without special relocation handling. Risk coverage is intentionally tiny.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_ehframe.s`
Purpose: debug-log test for `.eh_frame` record splitting and edge fixing on SystemZ. `main` has CFI directives and exception calls so the emitted `.eh_frame` contains a CIE and FDE; `FileCheck` matches `DWARFRecordSectionSplitter` and `EHFrameEdgeFixer` traces. Dependencies are phony externals and assert-enabled debug logging. Integration role: validates internal JITLink EH-frame graph construction rather than runtime behavior; risk is log-format coupling.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_abs16.s`
Purpose: success/failure coverage for `R_390_16`. Symbol `P` is an 8-byte object whose last halfword is relocated against absolute `X`; check asserts the final 64-bit object equals `X`, and error path expects “Pointer16 fixup” range failure at `0x10000`. Integration role: verifies 16-bit absolute range enforcement. Study note: `.short X` is the mechanism that forces the relocation kind.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_abs32.s`
Purpose: same pattern for `R_390_32`. `P` stores `.long X`, valid at `0x12345678` and failing beyond 32-bit range. Integration role: tests Pointer32 fixup emission and diagnostics. Risk is limited to absolute-data relocation, not instruction-form use.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_abs64.s`
Purpose: `R_390_64` absolute relocation test via `.quad X`. `P` is an 8-byte data object checked to equal the supplied absolute symbol. Integration role: ensures 64-bit pointer writes are handled. Note: the file comments mention failure cases, but only the success run is visible here.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_abs8.s`
Purpose: success/failure coverage for `R_390_8`. `P` is padded to 8 bytes with the last byte relocated to `X`; error path checks range rejection at `0x100`. Integration role: validates the smallest absolute fixup class and its bounds checking. Risk: only data-form relocation is covered.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_call_pic.s`
Purpose: PIC call-relocation test suite for local calls, external PLT calls that must keep stubs, PLT stub contents, and external calls relaxed from PLT to direct branch when in range. Important symbols are `test_call_local`, `test_call_extern_plt`, `test_call_extern_plt_stub`, and `test_call_extern`; checks inspect both call displacements and GOT/stub contents under fixed slab placement. Dependencies are absolute externals with chosen addresses to force in-range vs out-of-range cases. Integration role: exercises SystemZ `R_390_PC32DBL` / `R_390_PLT32DBL` lowering and post-allocation relaxation; risk is address-layout sensitivity.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_disp12.s`
Purpose: range test for `R_390_12` applied via explicit `.reloc .+2` on an `l` instruction. `decode_operand(main, 2)` must equal `DISP=0xFFF`, while `0x1000` must fail with “Pointer12 fixup”. Integration role: checks instruction-embedded displacement fixups, not just data relocations. Study note: the explicit relocation offset targets the instruction’s immediate field.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_disp20.s`
Purpose: analogous range test for `R_390_20` on `lg`. Valid maximum shown is `0x7FFFF`; larger values must fail. Integration role: covers split-field 20-bit displacement encoding. Risk is mostly fixup-range logic.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_got.s`
Purpose: exhaustive GOT-family relocation test for SystemZ across code and data forms: `GOTENT`, `GOTPLTENT`, `GOT12/20/16/32/64`, `GOTPLT*`, `GOTPC`, and `GOTPCDBL`. `main` materializes `_GLOBAL_OFFSET_TABLE_`, code labels use `.reloc` plus `larl`/load instructions, and data labels reserve fixup slots with `.space`. Dependencies are absolute `foo` and `bar`; integration role is validating both GOT entry synthesis and offset computation relative to GOT vs use-site. Risk: very broad but value-focused, so control-flow or dead-strip interactions are not covered.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_gotrel.s`
Purpose: tests GOT-relative and PLT-relative data relocations: `R_390_GOTOFF16/32/64` and `R_390_PLTOFF16/32/64`. Symbols `test_gotoff*` and `test_pltoff*` reserve data slots and checks compare against `bar - _GLOBAL_OFFSET_TABLE_` or `stub_addr(foo) - _GLOBAL_OFFSET_TABLE_`. Dependencies are slab placement plus absolute `foo`/`bar`. Integration role: ensures non-code relative-offset fixups use the correct GOT/PLT bases.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_pc.s`
Purpose: “just link” coverage for generated `R_390_PC16/32/64` from `.short/.long/.quad main-.` in `.rodata`. `main` is trivial; no explicit checks beyond successful linking. Integration role: sanity coverage for PC-relative data relocations. Risk: values are not asserted.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_pc16.s`
Purpose: boundary test for `R_390_PC16` and `R_390_PC16DBL`. `test_pc16` and `test_pc16dbl` are raw storage slots with explicit `.reloc` expressions against `.-OFFSET`; valid `OFFSET=0x8000`, invalid `0xFFFF` and `0x8001`. Integration role: checks signed delta range handling and DBL encoding expectations. Study note: `test_pc16dbl` doubles the symbolic delta in the expression to land on the encoded halfword value.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_pc32.s`
Purpose: same pattern for `R_390_PC32` and `R_390_PC32DBL`. Valid boundary is `0x80000000`, larger values must fail. Integration role: verifies 32-bit delta bounds and DBL handling. Risk remains limited to storage-form relocation.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_pc64.s`
Purpose: direct test of `R_390_PC64` in data. `test_pc64_foo` and `test_pc64_bar` are 8-byte slots relocated to `foo - self` / `bar - self` under slab allocation. Dependencies are absolute `foo`/`bar`. Integration role: ensures 64-bit PC-relative fixups use the fixup address as base.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_pcdbl.s`
Purpose: instruction-form coverage for `R_390_PC16DBL`, `R_390_PC12DBL`, and `R_390_PC24DBL` using `je` and `bprp` sequences with configurable gap sizes. Checks read the encoded branch fields and compare them to `(OFF >> 1)`. Integration role: verifies DBL-scaled PC-relative branch encoding across multiple field widths. Risk: relies on chosen `OFF*` values staying instruction-size compatible.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_plt.s`
Purpose: PLT relocation checks for `R_390_PLT32`, `R_390_PLT64`, and `R_390_PLT32DBL`. Data slots `test_plt*_{foo,bar}` must resolve to stub deltas, not raw target deltas. Dependencies are slab layout and distant externals to force stubs. Integration role: validates JITLink’s stub-address use for PLT relocations across widths.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_pltdbl.s`
Purpose: instruction-form PLT DBL relocations on z16 for 16/12/24-bit branch encodings. `test_plt16dbl`, `test_plt12dbl`, and `test_plt24dbl` branch to `external_addr*@plt`, and checks read the scaled displacement fields against stub deltas. Integration role: verifies SystemZ z16 branch formats plus PLT stub selection. Risk: tightly tied to z16-specific encodings.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/lit.local.cfg`
Purpose: gating config. It marks the directory unsupported unless `SystemZ` is in `config.root.targets`. Integration role: prevents irrelevant target runs. Risk is minimal but target-name dependent.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_abs.s`
Purpose: debug-log test that a COFF absolute symbol (`.set abs, 0x53`) becomes a defined graph symbol in the absolute section. `FileCheck` matches the graph-symbol creation trace and final addressable value. Integration role: validates COFF symbol-table import of absolute defs. Risk: depends on debug output wording and symbol index stability.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_comdat_weak.s`
Purpose: checks that a COMDAT `select-any` function section exports `func` as a weak graph symbol. `func` lives in a discardable `.text` COMDAT section, and `FileCheck` inspects the linker’s symbol creation trace. Integration role: covers COFF COMDAT/linkage mapping. Risk: no duplicate-resolution behavior here, only initial export strength.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_comdat_weak_duplicate.s`
Purpose: duplicate-weak-definition acceptance test. Two identical `COFF_comdat_weak_def.yaml` objects plus a caller object are linked, and `show-graphs` must show a single live weak `func` block without duplicate-definition failure. Dependencies are the YAML input objects. Integration role: verifies `IMAGE_COMDAT_SELECT_ANY` coalescing. Risk: graph-address checks are layout-specific but patterned.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_comdat_weak_plus_strong.s`
Purpose: intended failure test for weak COMDAT plus strong ordinary definition, currently `XFAIL`. Inputs combine `COFF_comdat_weak_def.yaml` and `COFF_strong_def.yaml`; expected behavior is duplicate-definition rejection, but the comment says current behavior is incomplete. Integration role: documents a known gap in COFF duplicate handling. Study note: the checked graph only demonstrates the strong section being present.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_common_symbol.s`
Purpose: debug-log test that COFF `.comm var,4,2` becomes a defined graph symbol in `(common)` with weak/default linkage semantics. `main` references `var(%rip)` to keep it relevant. Integration role: covers COFF common-symbol graphification. Risk: again mostly log-format coupling.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_directive_alternatename.s`
Purpose: success test for COFF `.drectve` `/alternatename:foo=foo_def`. `main` calls unresolved `foo`, but the directive aliases it to local `foo_def`, allowing successful linking. Integration role: validates parsing and applying linker directives embedded in sections. Risk: no explicit value check, only successful resolution.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_directive_alternatename_fail.s`
Purpose: control case proving failure without the alternatename directive. Same unresolved `foo` call remains and must produce “Symbols not found: [ foo ]”. Integration role: pairs with the previous test to isolate directive behavior. Risk: diagnostic-text coupling.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_directive_include.s`
Purpose: tests `/include:foo` handling by ensuring the included-but-undefined symbol survives dead stripping and produces a not-found error. `main` itself does nothing. Integration role: validates that `.drectve` include requests influence symbol liveness. Study note: this is about symbol retention, not resolution success.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_external_var.s`
Purpose: negative test for RIP-relative access to an external variable placed out of reach. `main` does `movl var(%rip), %eax`, and `-abs var=0x7fff00000000` should force relocation failure. Integration role: checks range diagnostics for COFF x86-64 PC-relative data loads. Risk: no `FileCheck`, so only nonzero failure is asserted.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_file_debug.s`
Purpose: debug-log test that a COFF file record symbol from `.file` is skipped during graph symbol creation. `main` is trivial; `FileCheck` matches the “Skipping FileRecord symbol” line. Integration role: ensures non-linkable debug records do not become graph symbols. Risk is log-output dependence.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_nolibrary_search.s`
Purpose: verifies that a weak external with `IMAGE_WEAK_EXTERN_SEARCH_NOLIBRARY` does not cause export/resolution of `func`. The YAML input defines weak external `func` with that characteristic; `main` calls `func` and link must fail. Integration role: tests COFF weak-external policy handling. Risk: only presence/absence of symbol resolution is checked.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_pdata_no_strip.s`
Purpose: ensures SEH unwind metadata for a live function is kept. `main` is annotated with `.seh_*`; `show-graphs` must show a live `.xdata` block. Integration role: dead-strip correctness for COFF unwind sections. Risk: only `.xdata` presence is checked, not exact `.pdata` contents.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_pdata_strip.s`
Purpose: opposite case: SEH metadata attached to an unreachable local `func` in `.func` should be dead-stripped. Graph output is checked for empty `.func`, `.pdata`, and `.xdata` sections. Integration role: validates liveness propagation into COFF unwind records. Study note: `main` does not reference `func`, so unwind data should not survive.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_small_pic_relocations.s`
Purpose: small but representative COFF x86-64 relocation suite. It checks `REL32` to local function/data (`callq`, `leaq`) and `ADDR64` via `.quad named_data`; `named_func`/`named_data` are local anchors. Integration role: validates standard fixup decoding under Windows COFF with x86 relaxations disabled. Risk: does not cover externals or stubs.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_static_var.s`
Purpose: debug-log test that a local `.data` symbol `var` becomes a graph symbol with local scope. `main` is unrelated; `FileCheck` inspects symbol-creation output. Integration role: covers COFF static data symbol visibility. Risk: output-format sensitivity.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_strong_duplicate.s`
Purpose: negative test for duplicate strong definitions. Two identical strong YAML objects define `func`, and `main` calls it; `llvm-jitlink` is expected to fail. Integration role: duplicate-definition detection for strong COFF symbols. Risk: no fine-grained `FileCheck`, just failure behavior.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/COFF_weak_external.s`
Purpose: debug-log test for COFF `.weak func` aliasing to its default definition. It checks creation of `.weak.func.default.main`, then `main`, then a weak external symbol `func`. Integration role: validates COFF weak-external modeling and alias graph symbol generation. Study note: this is linker graph behavior, not runtime relocation.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_R_X86_64_16.s`
Purpose: success/failure test for `R_X86_64_16` generated by `.short X`. `P` is padded to 8 bytes, and the whole object is checked to equal `X`; oversize `0x12345` must fail. Integration role: absolute 16-bit data fixup range enforcement. Risk: only ELF/x86-64 data-form use.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_R_X86_64_32.s`
Purpose: same pattern for `R_X86_64_32` via `.long X`. Valid 32-bit value succeeds, 33-bit one fails. Integration role: Pointer32 fixup handling. Study note: `main` only provides a text section so the object is linkable.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_R_X86_64_8.s`
Purpose: range test for `R_X86_64_8` via `.byte X`. `P` packs the relocated byte into an 8-byte object and failure is expected for `0x123`. Integration role: smallest ELF x86-64 absolute fixup path. Risk is narrow.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_R_X86_64_GOTPC32.s`
Purpose: verifies `_GLOBAL_OFFSET_TABLE_` PC-relative reference encoding. `main` uses `leal _GLOBAL_OFFSET_TABLE_(%rip), %ebx`, and the check compares the displacement to `_GLOBAL_OFFSET_TABLE_ - next_pc(main)`. Integration role: GOT-base materialization support. Study note: no actual GOT entries are needed.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_R_X86_64_NONE.yaml`
Purpose: synthetic YAML object proving `R_X86_64_NONE` is ignored and does not alter memory. `.data` starts with value `42`, `.rela.data` applies `R_X86_64_NONE` to symbol `P`, and the check expects the value unchanged. Integration role: defensive handling of no-op relocations. Risk: YAML schema correctness matters more than codegen.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_R_X86_64_PC.s`
Purpose: “link without failure” test for emitted `R_X86_64_PC8/16/32/64` in `.rodata` using `main-.`. Integration role: basic coverage for PC-relative data relocations of all widths. Risk: values are not asserted.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_R_X86_64_SIZE.s`
Purpose: tests `R_X86_64_SIZE32` and `R_X86_64_SIZE64` using `main@SIZE` expressions in both text and data, plus an intentional overflow case. Important detail: `main@SIZE + 2` and `+1` should fit, but `main@SIZE - 32` under `OVERFLOW` must exceed signed 32-bit fixup limits. Integration role: verifies ELF size-relocation evaluation and diagnostics. Study note: the failure message mentions target `(main + addend)` rather than a raw symbol address.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_absolute_relocations.s`
Purpose: tests `R_X86_64_32S` signed absolute instruction immediates. `test_abs_32S` performs `movl external_data_low, %eax` and `movl external_data_high, %esi`; checks ensure the low 32 bits are encoded correctly for both a small positive and high-sign-bit address. Integration role: validates signed-immediate absolute relocations in instructions. Risk: only lower-32-bit view is asserted.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_comdat.s`
Purpose: basic ELF COMDAT acceptance test with two groups (`g1`, `g2`) each spanning multiple sections. `g1/g2` call `test1/test2` in group-specific `.baz` sections, and `main` is trivial. Integration role: ensures JITLink handles ELF section groups/comdat without crashing. Risk: no coalescing or liveness assertions.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_common_var.s`
Purpose: checks GOT handling for an ELF common symbol. `load_common` uses `common_data@GOTPCREL(%rip)` with `movl` to suppress relaxation, and checks assert both GOT entry synthesis and zero-fill of `common_data`. Integration role: common-symbol materialization plus GOT access. Study note: the entry point is set to `load_common` to keep the test focused.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_debug_section_lifetime_is_NoAlloc.yaml`
Purpose: synthetic ELF with DWARF sections proving that non-`SHF_ALLOC` debug sections are assigned `NoAlloc` lifetime. The YAML includes `.debug_*`, `.eh_frame`, relocations from debug sections to text/debug peers, and checks consume JITLink debug logs. Integration role: memory-lifetime policy for debug-only sections. Risk: closely tied to debug logging and section-flag interpretation.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_ehframe_basic.s`
Purpose: debug-log test for basic `.eh_frame` parsing on ELF/x86-64, expecting two FDE keep-alive edges. `foo` throws, `main` has personality/LSDA and catch path, producing both `.eh_frame` and `.gcc_except_table` content. Dependencies are absolute `bar` and `_ZTIi`. Integration role: validates EH-frame parsing, personality/LSDA associations, and liveness propagation; risk is mostly debug-log dependence.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_ehframe_large_static_personality_encodings.s`
Purpose: tests large-code-model `.eh_frame` personality pointer encodings: direct `absptr` and indirect PC-relative sdata8 through `DW.ref.__gxx_personality_v0`. Functions `pe_absptr` and `pe_indir_pcrel_sdata8` each emit distinct exception metadata, and checks look for CIE personality edges to both `__gxx_personality_v0` and the indirection cell. Integration role: ensures JITLink decodes non-default DWARF personality encodings. Risk: subtle encoding-specific coverage only.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_empty_section.s`
Purpose: make sure an empty alloc/executable section (`.foo`) does not break ELF graphification. Only symbol `zero` marks the empty section; `main` contains a `nop`. Integration role: robustness against zero-sized sections. Risk: no behavioral assertions beyond successful linking.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_external_to_absolute_conversion.s`
Purpose: regression test for converting synthetic externals like `_GLOBAL_OFFSET_TABLE_` into absolute zero-valued locals when no real GOT is needed. `main` references `_GLOBAL_OFFSET_TABLE_` and `_foo@GOTOFF`, with phony externals enabled; success proves symbol-scope demotion avoids “unexpected definition” errors. Integration role: internal symbol-state normalization during GOT elimination. Study note: this is a pure linker-graph correctness test.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_got_plt_optimizations.s`
Purpose: tests x86-64 GOT/PLT bypass optimizations when targets are in range. `test_call_gotpcrelx` and `test_jmp_gotpcrelx` must rewrite indirect GOTPCREL call/jmp into direct branch opcodes, and `test_call_extern` must relax `@plt` to a direct call. Dependency is `extern_in_range32` placed within 32-bit reach. Integration role: validates post-allocation instruction rewriting, not just relocation values. Risk: opcode bytes make the test sensitive to exact optimization policy.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_large_pic_relocations.s`
Purpose: large-code-model PIC relocation coverage for `GOTPC64` and `GOT64`. `test_lg_pic_GOT` computes GOT base from `.L0$pb`; `test_gotpc64` and `test_got64` check 64-bit deltas to `_GLOBAL_OFFSET_TABLE_` and a GOT entry for `named_data`. Integration role: ensures large-model absolute-immediate forms are supported. Risk: only data/GOT address formation is checked.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_no_debug_info.s`
Purpose: smoke test that a normal ELF object without any debug info still links and runs under JITLink. Only a conventional frame-based `main` is present. Integration role: guards against assumptions that DWARF sections exist. Risk coverage is intentionally minimal.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_perf.s`
Purpose: integration test for Linux perf JIT dump support. The object contains three text sections with line info, CFI, and hand-authored DWARF sections; running with `JITDUMPDIR` and `-perf-support` must emit a perf dump file. Integration role: checks side-effect file generation and availability of unwind/debug metadata for perf. Risk: mostly filesystem/integration, not relocation math.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_shndex.s`
Purpose: stress test for extended section indices by generating tens of thousands of sections via macros before defining symbol `a`. `main` is trivial; success proves JITLink can read ELF objects using the extended symbol-table section index mechanism. Integration role: parser robustness for large section counts. Risk: no semantic relocation checking.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_small_pic_relocations.s`
Purpose: primary ELF/x86-64 small PIC relocation suite. It covers `PC32`, local and cross-section `PLT32`, out-of-range external `@plt` with GOT/stub synthesis, `GOTPCREL`, `REX_GOTPCRELX`, `GOTOFF64`, anonymous constant-pool references, BSS zero-fill, and alternate text-section symbol offsets. Dependencies are slab layout plus absolute externals; integration role is broad end-to-end coverage for common x86-64 ELF fixups and relaxation-suppression details. Risk: broad but still value-centric; stub-elimination or dead-strip edge cases are mostly elsewhere.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_vtune.s`
Purpose: integration test for VTune JIT event support. The single `main` function has CFI and GNU property notes; running with `-vtune-support` should print method load/unload messages. Integration role: debugger/profiler notification path, not relocation logic. Risk: depends on host feature `intel-jitevents`.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_weak_definitions.s`
Purpose: checks that two separately linked ELF objects agree on the chosen address for weak symbol `WeakDef`. This file provides a weak data definition, a global pointer `WeakDefAddrInThisFile`, and an anchor to `WeakDefAddrInExtraFile` from the extra object. Integration role: weak-definition coalescing consistency across files. Risk: only address equality is checked, not chosen contents.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_x86-64-freebsd-triple.s`
Purpose: triple-propagation test. A tiny FreeBSD-targeted object is linked with `-show-graphs`, and output must report a FreeBSD triple in the `LinkGraph`. Integration role: metadata fidelity from object to graph. Risk is purely diagnostic.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/COFF_comdat_weak_def.yaml`
Purpose: synthetic COFF object defining a 1-byte COMDAT code section `weakfunc` and external symbol `func` with `IMAGE_COMDAT_SELECT_ANY`. Integration role: fixture for duplicate/coalescing tests. Study note: section symbol is static; exported callable symbol is `func`.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/COFF_strong_def.yaml`
Purpose: synthetic COFF object providing a normal strong code definition of `func` in section `strongfunc`. Integration role: fixture for strong-duplicate and weak-plus-strong tests. Risk is minimal; it is intentionally tiny.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/COFF_weak_nolibrary_serach_def.yaml`
Purpose: fixture object with a weak external `func` using `IMAGE_WEAK_EXTERN_SEARCH_NOLIBRARY`, plus a function `using_func` that calls it. Integration role: feeds the no-library-search negative test to confirm that this weak-external mode does not implicitly resolve from libraries or export a usable symbol. Study note: the misspelling `serach` is in the filename, not behavior.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/ELF_weak_defs_extra.s`
Purpose: companion ELF object supplying another weak `WeakDef` plus `WeakDefAddrInExtraFile`. Integration role: weak coalescing/address-agreement fixture. Risk is tiny and intentional.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/MachO_GOTAndStubsOptimizationHelper.s`
Purpose: helper Mach-O object with function `bypass_got` that loads `_x@GOTPCREL`. Integration role: used with the main optimization test to prove JITLink can bypass a GOT access when target and use are in range. Study note: the helper has only the one GOT-form access.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/MachO_extra_def_strong.s`
Purpose: helper Mach-O object exporting strong data symbol `ExtraDef = 3`. Integration role: archive/hidden-loading/linker-private tests use it as an external definition. Risk: simple fixture.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/MachO_extra_def_weak.s`
Purpose: helper Mach-O object exporting weak `ExtraDef = 2` and pointer `ExtraDefAddrInExtraFile`. Integration role: fixture for weak-definition agreement tests. Study note: `.weak_definition` is the Mach-O-specific linkage feature under test.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/MachO_global_absolute_def.s`
Purpose: helper providing a global absolute symbol `_AbsoluteSymDef = 0x01234567` and a data object `_GlobalAbsoluteSymDefValue` initialized from it. Integration role: used to prove global absolute definitions are visible cross-object. Risk: fixture only.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/MachO_global_linker_private_def.s`
Purpose: helper defining a global symbol `l_foo` with the Mach-O linker-private prefix. Integration role: proves global linker-private names remain externally resolvable. Study note: the prefix alone does not imply local scope.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/MachO_internal_linker_private_def.s`
Purpose: helper defining non-global `l_foo`. Integration role: negative half of linker-private resolution tests, demonstrating that unexported linker-private symbols cannot satisfy external references. Risk: fixture only.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/MachO_local_absolute_def.s`
Purpose: helper defining local absolute `_AbsoluteSymDef = 0x89ABCDEF` and exporting `_LocalAbsoluteSymDefValue` initialized from it. Integration role: demonstrates local absolute definitions work internally without being globally visible. Study note: only the value-holding symbol is exported.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/MachO_self_relocation.s`
Purpose: Mach-O fixture exercising self-referential RIP-relative relocations and comparing addresses formed inside `_form_func_ptr` and outside in `_other`. `_main` returns nonzero if the two computed pointers differ. Integration role: relocation correctness for references to the defining function itself. Risk: no JITLink-specific checks in the source, but behavior depends on exact PC-relative fixups.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/MachO_test_harness_test.s`
Purpose: harness fixture exposing public/private callable symbols, interposable symbols, a used weak def, and intentionally unresolved externals in dead code. Integration role: loaded under `-harness` to test symbol visibility, interposition, and that unused unresolved externals do not block linking. Study note: it also exports pointers to the interposed symbols so the harness can compare observed addresses.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/Inputs/libFooUniversalDylib.yaml`
Purpose: synthetic universal Mach-O dylib with x86_64 and arm64 slices, both exporting `_foo`. Integration role: verifies `-weak_library` can consume a fat/universal binary and select the proper slice. Important structure includes full load commands, export trie, symtab, unwind info, and chained fixups for both architectures. Risk: fixture complexity is high; failures may reflect YAML/schema changes as much as linker behavior.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/LocalDependencyPropagation.s`
Purpose: ORC debug-log test for dependency simplification. `_baz` jumps to local `_bar`, which jumps to `_foo`, which jumps to external `_external_func`; checks ensure dependencies collapse to the external only after simplification. Integration role: validates local dependency elimination in ORC emission logic. Risk: purely diagnostic, but important for correct materialization ordering.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO-check-dwarf-filename.s`
Purpose: debugger-support test that DWARF line tables yield a source filename. The object includes dense DWARF v5-style `__debug_*` content plus line-table entries for `check-dwarf-filename.c`; debug logs must say that filename was chosen. Integration role: source metadata extraction for debug registration. Risk: large DWARF blob is handcrafted and format-sensitive.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_GOTAndStubsOptimization.s`
Purpose: Mach-O version of GOT/stub bypass optimization. `bypass_stub` calls helper `bypass_got`, and checks require both the call and helper GOT load to be rewritten to direct in-range references to `bypass_got` and `_x`. Dependencies include the helper object and slab allocation. Integration role: post-allocation optimization for Mach-O stubs/GOT. Risk: exact opcodes and in-range layout assumptions are central.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_absolute_symbols.s`
Purpose: verifies both global and local Mach-O absolute defs can initialize exported data values correctly when linked from extra objects. `extra_files_anchor` forces materialization of helper-file symbols; checks assert the loaded 32-bit values `0x01234567` and `0x89ABCDEF`. Integration role: Mach-O absolute symbol resolution across object boundaries. Risk: only data-value observation is tested.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_archive_load_hidden_expect_failure.s`
Purpose: negative test for loading an archive into a hidden JITDylib and then referencing its symbol from another JITDylib. `ExtraDefRef` points at `ExtraDef`, and linking with `-hidden-lExtraDef` in named JITDylib `Foo` should leave that symbol invisible here. Integration role: symbol-visibility enforcement when loading archives hidden. Risk: only failure behavior, no `FileCheck`.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_archive_load_hidden_expect_success.s`
Purpose: success counterpart where hidden loading is done into the same linkage context, so `ExtraDefRef` may resolve `ExtraDef`. It tests both `-hidden-lExtraDef` and `-load_hidden libExtraDef.a`. Integration role: verifies object-interface rewriting for hidden archive loads without breaking intra-JITDylib use. Study note: same source as failure case, but different load topology.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_archive_support.s`
Purpose: basic archive-loading support test for Mach-O/JITLink. `ExtraDefRef` references `ExtraDef`, which is provided either via `-lExtraDef` in `-L%t` or by directly naming the archive. Integration role: archive member extraction and cross-JITDylib resolution. Risk: no value checks beyond success.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_archive_two_objects_same_name.s`
Purpose: regression test for generated `__inits` symbol naming when two static archives contain object files with the same basename (`myobj.o`). Split-file content creates two archives, each with a mod-init section, then `main` calls `_myobj1` and `_myobj2`; link must succeed without init-symbol collision. Integration role: archive/object identity hygiene. Risk: relies on internal name-generation policy.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_compact_unwind.s`
Purpose: debug-log test for splitting `__LD,__compact_unwind`. `_main` has CFI-generated unwind info, and logs must show the compact unwind section split into one record pointing back to `_main`. Integration role: Mach-O unwind graphification. Risk: log-format dependence.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_cstring_section_alignment.s`
Purpose: debug-log test for Mach-O C-string section graphification and alignment handling. The `__TEXT,__cstring` section contains one 15-byte string aligned to 16; logs should show block creation with `align = 16` and `align-ofs = 0`. Integration role: cstring splitting/alignment correctness, especially around EH-frame symbol ordering assertions noted in the comment. Risk: diagnostic dependence.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_cstring_section_splitting.s`
Purpose: verifies that Mach-O cstring sections split on null terminators, not symbol boundaries. `hook` references `l_str.1`, while surrounding literals and mid-string symbol `l_str.3` create dead blocks; checks count dead-stripped symbols and blocks. Integration role: literal-section graphification and dead stripping. Study note: anonymous start of `"defghi"` should remain a single block despite `l_str.3`.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_ehframe_canonical_symbol_comparison.s`
Purpose: regression test that EH-frame PC-begin candidate sorting prefers the text symbol `_main` over common symbol `_X` when both are at address zero. Successful linking avoids an assert. Integration role: canonical symbol selection during FDE edge fixing. Risk: no explicit `FileCheck`; it is guarding against a crash/assert.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_empty_section.s`
Purpose: ensures an empty `__TEXT,__text` section does not break linking. `hook` lives in `__TEXT,__const` and is used as entry. Integration role: zero-sized regular section robustness. Risk is minimal.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_foo-in-weak-dylib.s`
Purpose: checks `-weak_library` handling for a universal dylib fixture. `_main` may tail-jump to `_foo`; linking succeeds when `_foo` comes from the weak-loaded fat dylib. Integration role: weak dylib import plus fat-binary slice selection. Risk: no explicit resolution-value check.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_gdb_jit_nonzero_alignment_offsets.s`
Purpose: regression test that debugger-support logic tolerates text blocks with nonzero alignment offsets after weak definition coalescing. This file weak-defines `ExtraDef`, then defines `_main`; the external strong `ExtraDef` override should leave `_main` as the only text block with alignment offset 4. Integration role: GDB JIT registration robustness with unusual block layout. Risk: success-only, but targets a subtle crash class.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_initializers.s`
Purpose: smoke test for presence of Mach-O initializers (`__mod_init_func`). `_foo` is listed in the initializer section, and `_main` is trivial. Integration role: ensures init-section parsing/materialization does not fail even though ORC runtime is absent and initializers are not run. Risk: behavior beyond successful load is intentionally not exercised.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_linker_private_symbols.s`
Purpose: checks cross-object resolution rules for linker-private-prefixed names. `_main` jumps to `l_foo`; link should succeed with the helper that exports global `l_foo` and fail with the helper that keeps it internal. Integration role: Mach-O symbol-visibility semantics independent of naming convention. Risk: binary success/failure only.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_llvm_jitlink_alias_option.s`
Purpose: tests CLI aliasing support via `-alias x=y`. `_main` loads `x@GOTPCREL`, while only `y` is defined in data. Integration role: command-line symbol alias injection into resolution. Risk: no explicit value check beyond successful link/load.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_lookup_section_end_by_address.s`
Purpose: regression test for relocations to anonymous section-end labels. `_R` stores `L__anon_end`, and `_main` loads `_R(%rip)`. Integration role: address lookup for anonymous end-of-section references in Mach-O. Risk: success-only.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_non_subsections_via_symbols.s`
Purpose: debug-log test that absence of `.subsections_via_symbols` causes one block per section rather than per symbol. `__DATA,__data` contains `_main` and `_b`, and logs should show a single block spanning both symbols. Integration role: Mach-O atomization policy. Risk: output-format dependence.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_relocations.s`
Purpose: comprehensive Mach-O x86-64 relocation suite. It covers common symbols, local/external branches, GOTPCREL loads and compare-addend cases, external call stubs, signed relocations, unsigned absolute relocations, subtractor relocations in multiple symbolic forms including `alt_entry`, GOT data relocations, no-dead-strip sections/symbols, zerofill, and section alignment. Dependencies are slab placement and absolute externals; integration role is broad end-to-end relocation coverage for Mach-O graph building, stub/GOT synthesis, subtraction expressions, and dead-strip rules. Risk: dense, highly layout-sensitive, and the most important study target in this subset for Mach-O relocation behavior.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_same_section_name_different_segment_names.s`
Purpose: ensures Mach-O sections are keyed by full `(segment, section)` pair, not just section name. It defines `__TEXT,__const` and `__DATA,__const` simultaneously. Integration role: section identity correctness. Risk: success-only.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_subtractor_single_block.yaml`
Purpose: synthetic Mach-O object proving `X86_64_RELOC_SUBTRACTOR` works even when fixup and target reside in the same block, here within `__eh_frame`. The YAML also includes `__compact_unwind` and named symbols `EH_Frame1`, `func.eh`, `_main`. Integration role: exercises a tricky subtractor-within-single-block case that can arise in unwind sections. Risk: highly coupled to handcrafted Mach-O/YAML structure.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_test_harness_harness.s`
Purpose: harness object for `-harness` testing. `_main` calls public and private functions from the test object, locally defines interposing replacements, and stores addresses observed by the harness; checks assert harness/test agreement on interposed symbol addresses. Integration role: validates harness linking semantics, private-symbol access, interposition, and ignoring dead unresolved externals in the tested object. Risk: specialized but central to JITLink’s test harness model.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_thread_bss.s`
Purpose: checks that Mach-O `__thread_bss` is treated as zero-fill. Symbol `X` is declared with `.tbss`, and check expects zero. Integration role: TLS zero-fill section handling. Risk: only zero-initialization is covered, not TLS access semantics.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_unnamed_external.yaml`
Purpose: negative parser test for a Mach-O external symbol entry with `n_strx = 0` and thus no name. `_anchor` is valid; the second external/common symbol is malformed, and JITLink must error cleanly instead of crashing. Integration role: robust symtab validation. Risk: YAML/schema sensitive.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_weak_definitions.s`
Purpose: Mach-O analogue of the ELF weak-definition agreement test. It weak-defines `ExtraDef`, exports `ExtraDefAddrInThisFile`, and anchors `ExtraDefAddrInExtraFile` from the companion object; check asserts the pointers match. Integration role: weak coalescing consistency on Mach-O. Risk: only address agreement, not chosen payload, is observed.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_weak_local.s`
Purpose: verifies that a weak local definition is accepted and linkable. `_foo_weak` is `weak_definition` but not global; `_main` jumps to it, and graph output should show weak/local/live linkage. Integration role: local weak-symbol modeling. Risk: only display/acceptance, not coalescing behavior.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_weak_references.s`
Purpose: tests weak-reference GOT semantics with and without a definition of `bar`. `_main` does `cmpq $0, bar@GOTPCREL(%rip)` and `.weak_reference bar`; checks require GOT entry contents to be `bar` when present or `0` when absent. Integration role: unresolved-weak handling on Mach-O. Study note: this is a precise symbol-absence semantic test.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_zero_fill_alignment.s`
Purpose: ensures zerofill section alignment works relative to preceding lower-aligned data. `_low_aligned_data` is byte-aligned, then `_higher_zero_fill_align` is declared in zerofill with 8-byte alignment and used as entry. Integration role: zero-fill allocation and alignment correctness. Risk: success-only.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/lit.local.cfg`
Purpose: target gating plus optional feature propagation. It disables the directory unless `X86` is present, and adds `intel-jitevents` when configured. Integration role: test selection and feature flags. Risk is configuration-name coupling.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86/ELF_external_to_absolute_conversion.s`
Purpose: 32-bit ELF regression test matching the x86-64 GOT-to-absolute conversion case. `main` computes GOT base via call/pop and references `_GLOBAL_OFFSET_TABLE_` plus `a@GOTOFF`; successful linking proves synthetic `_GLOBAL_OFFSET_TABLE_` became a local absolute without definition conflicts. Integration role: graph symbol normalization on ELF/i386. Risk: success-only but important for GOT-elision correctness.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86/ELF_x86_absolute_relocations_16.s`
Purpose: tests 16-bit absolute relocations in 16-bit code mode using `retw $external_data` and `retw $external_data+23`. Checks decode instruction immediates directly. Integration role: ensures i386 backend handles `.code16` absolute fixups. Risk: unusual mode-specific coverage.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86/ELF_x86_absolute_relocations_32.s`
Purpose: 32-bit absolute relocation checks on i386 instructions. `foo` and `bar` load `external_data` and `external_data + 4000` into `%eax`, and checks decode those immediates. Integration role: baseline absolute instruction fixup support on ELF/i386. Risk is narrow.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86/ELF_x86_minimal.s`
Purpose: minimal successful i386 PIC object load. `main` is ordinary stack-frame code returning `42`. Integration role: sanity baseline for JITLink x86 support. Risk coverage is intentionally tiny.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86/ELF_x86_pc_relative_relocations_32.s`
Purpose: i386 PC-relative relocation checks for both positive and negative/addended targets. `bar` calls `foo`, and `baz` calls `fooz+1`; checks compare decoded displacements to `foo - next_pc(bar)` and `fooz - next_pc(baz) + 1`. Integration role: validates addends and sign for `R_386_PC32`-style branches. Study note: `fooz+1` is the interesting edge case.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86/ELF_x86_small_pic_relocations_got.s`
Purpose: i386 small PIC GOT relocation suite. It covers `@GOT` with addends, `R_386_GOT32X` via explicit GOT-base setup, and `@GOTOFF` immediates; checks verify both GOT entry contents and encoded offsets from `_GLOBAL_OFFSET_TABLE_`. Integration role: core ELF/i386 GOT handling. Risk: optimizer interactions are suppressed by explicit code structure.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86/ELF_x86_small_pic_relocations_plt.s`
Purpose: i386 PLT relocation test for external calls. `test_call_extern_plt` calls `external_func@plt + 53`; comments note that on ELF/x86 the PLT call is always optimized away to a direct PC-relative call, but the GOT/PLT entries are still created. Integration role: verifies branch relaxation while preserving GOT entry synthesis. Study note: the explicit `+53` addend checks addend preservation through the optimization.

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86/lit.local.cfg`
Purpose: target gating for JITLink x86 tests. Unsupported unless `X86` is enabled. Integration role: keeps i386-specific tests off non-x86 builds.

## `sources/llvm-project/llvm/test/ExecutionEngine/MCJIT/lit.local.cfg`
Purpose: broad MCJIT test gating based on built targets, host architecture, target triple quirks, and `native` availability. It rejects unsupported host arches, 32-bit Darwin i386, non-ppc64 PowerPC, and cross-compilation setups. Integration role: ensures MCJIT tests only run in environments where execution is expected to work. Risk: arch-name normalization mismatch is noted in comments.

## `sources/llvm-project/llvm/test/ExecutionEngine/MCJIT/remote/lit.local.cfg`
Purpose: remote-MCJIT gating adjustments for ARM subtargets. It disables on `armv4`/`armv5` and leaves an older `armv7` restriction commented out. Integration role: environment filtering around known remote support gaps. Risk: target-triple substring dependence.

## `sources/llvm-project/llvm/test/ExecutionEngine/Orc/lit.local.cfg`
Purpose: tiny gate disabling Orc tests on AIX. Integration role: platform exclusion for known incompatibility. Risk: minimal.

## `sources/llvm-project/llvm/test/ExecutionEngine/OrcLazy/lit.local.cfg`
Purpose: host-arch and Windows gating for OrcLazy tests. It permits a fixed set of host arch strings and disables the suite on `win32` because COFF rtld is known-broken. Integration role: execution-environment filtering. Risk: host-arch naming assumptions.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/AArch64/COFF_AArch64.s`
Purpose: large COFF/AArch64 RuntimeDyld relocation suite. It covers branch relocations (`REL21`, `BRANCH26`, `BRANCH19`, `BRANCH14`), page-base/page-offset relocations (`ADRP`+`LDR`, `ADD PAGEOFF`), absolute/data relocations (`ADDR64`, `ADDR32`, `ADDR32NB`), section/SECREL metadata, and Thumb-like image-relative helpers such as `.secidx`/`.secrel32`. Integration role: broad Windows/AArch64 RuntimeDyld fixup validation with both code and data forms. Risk: some `TODO` checks show incomplete operand verification for high-half movt-like cases elsewhere in the suite pattern.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/AArch64/ELF_ARM64_BE-relocations.s`
Purpose: AArch64 big-endian ELF relocation test. `g` assembles `movz/movk` absolute chunks for `f`; data object `k` stores `f`, and `r` stores `Q-.` and `f-.` style PC-relative values; checks read raw instruction/data bytes as BE-ordered words. Integration role: verifies endianness-correct relocation application. Risk: byte-level expectations are highly encoding-sensitive.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/AArch64/ELF_ARM64_NONE.yaml`
Purpose: parser robustness test ensuring `R_AARCH64_NONE` does not abort RuntimeDyld. The YAML defines `.text` plus a `.rela.text` entry of type `R_AARCH64_NONE`. Integration role: no-op relocation acceptance. Risk: success-only.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/AArch64/ELF_ARM64_PIC_relocations.s`
Purpose: PIC/GOT relocation test for RuntimeDyld on ELF/AArch64. It materializes GOT pages for externals `f`, `g`, and local `_s` using `adrp`/`ldr`, then checks both GOT contents and encoded page/slot offsets under explicit `.got` placement. Integration role: validates AArch64 GOT-page and GOT-lo12 relocation handling. Study note: mapping `.got` to a page boundary makes the page-delta math easy to assert.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/AArch64/ELF_ARM64_TSTBR14.s`
Purpose: checks `tbnz` branch relocation encoding on AArch64. `_main` branches back to `foo`, and the final word is checked directly. Integration role: specialized test for 14-bit test-and-branch relocation handling. Risk: only one specific encoding form.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/AArch64/ELF_ARM64_local_branch.s`
Purpose: verifies a local backward branch to `_label1` encodes correctly even with weak symbol declaration. `_main` branches to `_label1`, and the final instruction word is checked. Integration role: direct local branch relocation on AArch64 ELF. Risk is narrow.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/AArch64/ELF_ARM64_relocations.s`
Purpose: broad ELF/AArch64 RuntimeDyld relocation suite. It covers absolute MOVW chunk relocations, load/store low-12 relocations of multiple widths, `ADRP` page-high and `ADD` low-12, absolute data relocations (`ABS16/32/64`), and PC-relative data relocations in `k`/`r`. Integration role: main instruction/data relocation coverage for AArch64 RuntimeDyld. Risk: dense instruction-encoding checks make it sensitive to assembler output conventions.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/AArch64/ELF_ARM64_xsec_branch.s`
Purpose: cross-section branch/stub test. `_main` in `.text.main` branches to `_label1` in `.text.label1`; expected encoding is to a stub in `.text.main`, not directly back, because final section layout is not assumed during stub generation. Integration role: conservative stub creation across sections. Study note: this captures a linker-design choice, not ISA necessity.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/AArch64/MachO_ARM64_relocations.s`
Purpose: Mach-O/AArch64 RuntimeDyld relocation suite. It checks branch26, page/pageoff pairs, GOT-load page/pageoff pairs, explicit addends, unsigned pointer relocations, subtractor, and pointer-to-GOT 32-relative / 64-absolute forms. Dependencies include mapped text address and dummy external `_dummy1`. Integration role: broad Mach-O ARM64 relocation correctness. Risk: multiple relocation families packed into one file make failures harder to localize.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/AArch64/lit.local.cfg`
Purpose: gating for AArch64 RuntimeDyld tests. Disabled unless `AArch64` is built. Integration role: suite filtering.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/ARM/COFF_Thumb.s`
Purpose: COFF/Thumb RuntimeDyld test covering MOV32T relocations, dllimport stubs, `ADDR32NB`, `SECTION`, `SECREL`, branch-to-thumb low-bit semantics, and data-symbol address formation. Important symbols are `function`, `main`, `__imp_ExitProcess`, `branch_to_thumb_func`, and `ref_to_data_symbol_addr`. Integration role: ARM/Thumb COFF relocation correctness, especially import stubs and thumb-bit handling. Risk: some branch relocation examples are commented out, so coverage is focused on remaining forms.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/ARM/ELF_ARM_EXIDX_relocations.s`
Purpose: tests `.ARM.exidx` generation/fixup for ARM EHABI unwind tables. Function `g` is bracketed by `.fnstart/.fnend`, and checks assert exidx word 0 equals the function-prel31 delta while word 1 contains compact unwind opcodes. Integration role: exception index relocation handling. Risk: narrow but important for unwinding.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/ARM/MachO_ARM_PIC_relocations.s`
Purpose: Mach-O ARM PIC relocation suite. It checks section-difference relocations in `movw/movt`, stub generation for external/common symbol `baz` and internal symbol `bar`, ordinary absolute data relocation `bar + 4`, and non-lazy symbol pointer fixup `foo$non_lazy_ptr`. Integration role: ARM Mach-O PIC and stub semantics. Study note: `reverse_iteration` is required, hinting at ordering sensitivity in relocation processing.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/ARM/MachO_Thumb_Relocations.s`
Purpose: Mach-O Thumb/ARM interworking stub test. It verifies that Thumb callers get Thumb-mode stubs, ARM callers get ARM-mode stubs, and thumb callees are referenced with low bit set while ARM callees are not. Integration role: interworking-correct stub synthesis and low-bit address semantics. Risk: exact stub opcodes are asserted.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/ARM/lit.local.cfg`
Purpose: target gating for ARM RuntimeDyld tests. Unsupported unless `ARM` exists. Integration role: suite filtering.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/BPF/abs64-relocation.s`
Purpose: BPF RuntimeDyld test for `R_BPF_64_ABS64`. Global `gbl` stores function `g`, and the check expects the data slot to equal the `.text` section address. Integration role: absolute function-address relocation for BPF. Risk: minimal.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/BPF/lit.local.cfg`
Purpose: target gate for BPF RuntimeDyld tests. Integration role: disables suite unless `BPF` is built.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/BPF/nodyld32-64-relocations.s`
Purpose: tests that `R_BPF_64_64` and `R_BPF_64_NODYLD32` are ignored. `_main` loads address of `a`, but checks require the immediate low 32 bits and BTF reference `btf_a` to remain zero; `a` itself in BSS must also be zero. Integration role: no-op/ignored relocation policy for BPF plus resilience with BTF metadata present. Study note: `.BTF` content is included specifically to generate the ignored relocation case.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/LoongArch/ELF_LoongArch_relocations.s`
Purpose: broad LoongArch64 RuntimeDyld relocation suite. It covers absolute split immediates (`ABS_HI20`, `ABS_LO12`, `ABS64_LO20`, `ABS64_HI12`), branch forms (`B26`, `CALL36`), PC-relative address materialization, GOT PC-relative forms, and large-range PC/GOT sequences in custom-mapped sections. Integration role: comprehensive instruction-fixup coverage for LoongArch ELF. Risk: encoding checks are dense and rely on carefully chosen mapped section addresses.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/LoongArch/lit.local.cfg`
Purpose: target gating for LoongArch RuntimeDyld tests. Integration role: suite filtering.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/Mips/ELF_Mips64r2N64_PIC_relocations.s`
Purpose: MIPS64 N64 PIC relocation suite for RuntimeDyld. It checks data `R_MIPS_PC32`, call/jump relocations (`R_MIPS_26`, `R_MIPS_PC16`), GP-relative GOT setup for `%gp_rel(main)`, `%got_page/%got_ofst` for `_str`, `%got_disp(var)`, and `%call16(bar)` entries. Dependencies include mapped text sections and an external function object defining `foo`. Integration role: core N64 PIC/GOT/call relocation handling. Risk: MIPS GP conventions and ABI-specific GOT layout make this a high-value but subtle file.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/Mips/ELF_N32_relocations.s`
Purpose: N32 variant of the previous MIPS PIC suite. It keeps the same `%got_page`, `%got_ofst`, `%got_disp`, and `%call16` checks but with 32-bit GOT entry sizing expectations. Integration role: ABI-specific relocation/layout differences for N32. Study note: comments explicitly call out 4-byte GOT entries versus 8-byte in N64.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/Mips/ELF_N64R6_relocations.s`
Purpose: MIPS64R6 relocation test focused on newer PC-relative instruction forms: `R_MIPS_PC18_S3`, `PC19_S2`, `PC21_S2`, `PC26_S2`, `PCHI16`, and `PCLO16`. Function `bar` is just a relocation carrier. Integration role: instruction-encoding support for R6-specific branch/address forms. Risk: narrow but ABI/ISA-version specific.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/Mips/ELF_O32R6_relocations.s`
Purpose: O32R6 analogue covering `PC19_S2`, `PC21_S2`, `PC26_S2`, `PCHI16`, and `PCLO16`. Integration role: same relocation families as above but on 32-bit ABI rules. Risk: compact, instruction-form only.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/Mips/ELF_O32_PIC_relocations.s`
Purpose: O32 PIC relocation suite. It tests absolute/data `R_MIPS_32`, `R_MIPS_PC32`, branch/call `R_MIPS_26` and `R_MIPS_PC16`, and `%hi/%lo` with and without addends for symbol `var+8`. Integration role: baseline O32 relocation behavior including addend handling. Study note: common symbol `var` is used to force interesting `%hi/%lo` computations.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/Mips/lit.local.cfg`
Purpose: target gating for MIPS RuntimeDyld tests. Integration role: suite filtering.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/PowerPC/Inputs/ppc64_elf_module_b.s`
Purpose: helper PPC64 ELF object defining `foo` with explicit global entry point `foo_gep` and local entry point `foo_lep`, plus a TOC entry `.LC0` to a constant float. Integration role: used by PPC64 relocation tests to ensure callers with different TOCs target the global entry point and recover callee TOC properly. Risk: helper only, but its exposed labels are essential to stub checks.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/PowerPC/lit.local.cfg`
Purpose: target gate for PowerPC RuntimeDyld tests. Integration role: suite filtering.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/PowerPC/ppc32_elf_rel_addr16.s`
Purpose: PPC32 RuntimeDyld test for split absolute-address relocations via `elements@ha` / `elements@l`. Function `lookup` indexes into global array `elements`, and checks assert the high/low 16-bit pieces of the symbol address. Integration role: classic PPC high-adjusted / low relocation handling. Risk: only data-address formation.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/PowerPC/ppc64_elf.s`
Purpose: PPC64 RuntimeDyld call-stub test for global-entry-point calls across TOCs. `bar` sets up TOC, calls external `foo`, and checks inspect stub instructions to ensure pieces of `foo_gep` are loaded, plus the branch displacement points to the stub. Dependency is the helper module exposing `foo_gep`. Integration role: validates PPC64 ABIv2 call stubs in RuntimeDyld. Risk: stub-byte checks are architecture- and implementation-specific.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/PowerPC/ppc64_reloc.s`
Purpose: PPC64 RuntimeDyld test for preserving branch LK flag on `bl` vs `b`, run in both little- and big-endian modes. `func` is a TOC-using caller to `foo`, and checks read instruction bit 0 at `call_bl` and `call_b`. Integration role: parity with the JITLink version for RuntimeDyld. Risk: only opcode-bit semantics are checked.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/SystemZ/cfi-relo-pc64.s`
Purpose: dual-purpose SystemZ test. First it uses `llvm-readobj`/`FileCheck` to prove `.rela.eh_frame` contains `R_390_PC64` to `foo` and `R_390_PC32` to `.text`; then RuntimeDyld links it with globals to ensure those relocations are fixable. Integration role: EH-frame relocation generation plus consumer support. Risk: split between object-format validation and linker behavior.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/SystemZ/lit.local.cfg`
Purpose: target gate for SystemZ RuntimeDyld tests. Integration role: suite filtering.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/COFF_i386.s`
Purpose: COFF/i386 RuntimeDyld relocation suite. It covers `REL32` calls/jumps, import-pointer indirection via `__imp__ExitProcess`, `DIR32NB`, `SECTION`, `SECREL`, and addends on absolute/image-relative/section-relative data relocations. Integration role: broad Windows i386 relocation correctness including import stub synthesis. Risk: combines many semantics into one file but is still value-check oriented.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/COFF_x86_64.s`
Purpose: COFF/x86-64 RuntimeDyld suite. It tests `secidx`, RIP-relative load of a literal in discardable `.rdata`, dllimport call/load stubs for function and data, absolute data relocation to `F`, and tolerance for BSS sections. Integration role: core COFF x86-64 relocation and import handling. Risk: exact stub-address checks are implementation-specific.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/COFF_x86_64_IMGREL.s`
Purpose: specific test for `@IMGREL` and `SECREL32` on COFF/x86-64. Instruction immediates in `F` reference `.text` and `.rdata` RVAs relative to a large `target-addr-start`; data label `rel1` uses `.secrel32 string`. Integration role: verifies image-relative relocation math is RVA-based, not absolute-address based. Risk: relies on chosen target base.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/CommonSymbols_allocation.s`
Purpose: stress test for allocating many ELF common symbols (`o1`..`o42`). `main` reads `o42`; success means RuntimeDyld can allocate and resolve a larger common-symbol set. Integration role: common-section allocator robustness. Risk: no explicit layout/value checks.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/ELF-large-pic-relocations.s`
Purpose: x86-64 large-model PIC RuntimeDyld test. `lea_*` functions compute addresses of static/global/external arrays using `_GLOBAL_OFFSET_TABLE_`, `@GOTOFF`, and `@GOT`; checks assert GOT-base deltas, GOTOFF values, and GOT slot index 0 for `extern_data`. Integration role: large-model PIC relocation support. Study note: comments derive the source C intent, which helps map the sequences.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/ELF-relaxed.s`
Purpose: regression test that RTDyldELF does not crash on a relaxed relocation case involving `foo.c@GOTPCREL`. The file intentionally says “unimplemented relocation” used to crash. Integration role: robustness in presence of relaxed/odd ELF symbol references. Risk: success-only.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/ELF_STT_FILE.s`
Purpose: verifies RTDyldELF ignores `STT_FILE` symbols even when real global symbols share those names (`foo.c`, `bar.c`). `_main` references both via `@GOTPCREL`. Integration role: symbol-table classification correctness and collision avoidance. Risk: no explicit checks beyond non-crash/success.


