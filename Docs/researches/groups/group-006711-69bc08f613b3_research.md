## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/ELF_STT_GNU_IFUNC.s`
Purpose: end-to-end RuntimeDyld test for ELF `STT_GNU_IFUNC` on x86_64 Linux, exercising execution and relocation verification. Important symbols are split across embedded `test_runner.s` and `func_defs.s`: `_main`, `local_real_func`, `local_indirect_func_resolver`, `indirect_func`, `normal_func`, and `ifunc_resolver`; `.type ... @gnu_indirect_function` plus `.set` model GNU IFUNC aliases, and `rtdyld-check` compares `lea`-derived addresses to ensure stable target identity. Dependencies/integration: `split-file`, `llvm-mc`, and `llvm-rtdyld` with both `-verify` and `-execute`; this sits in RuntimeDyld’s ABI-sensitive ELF relocation coverage. Risks/study notes: covers local vs external IFUNC and PLT calls well, but comments contain typos and one stale value note (`normal_func` comment says `0x23`, code returns `0x34`).

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/ELF_x64-64_PC8_relocations.s`
Purpose: verifies `R_X86_64_PC8` relocation handling for short PC-relative branches. Symbols are `bar` and `baz`, with `jrcxz bar` in `.text.baz` forcing the relocation and two `llvm-rtdyld -map-section` invocations checking both section orderings. Dependencies/integration: assembled with `llvm-mc`, loaded by `llvm-rtdyld` under Linux ELF. Risks/study notes: minimal code means it isolates relocation math cleanly; the important detail is that swapped mappings should still relocate correctly.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/ELF_x64-64_PIC_relocations.s`
Purpose: PIC relocation test for GOT-based access to an external global. The key symbol is `foo`, whose `movq G@GOTPCREL(%rip), %rax` plus dereference exercises ELF x86_64 GOTPCREL relocation against external `G` produced from `Inputs/ExternalGlobal.ll`; the second RUN maps two copies more than 2GB apart to stress large address separation. Dependencies/integration: `llvm-mc`, `llc`, and `llvm-rtdyld`; it validates RuntimeDyld’s PIC and GOT behavior, not program semantics. Risks/study notes: the embedded LLVM IR comment says `ret i32 %ret` although the source file returns through `%eax` after loading a pointer-sized address; treat the assembly as authoritative.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/ELF_x86-64_PIC-small-relocations.s`
Purpose: tiny FreeBSD/x86_64 test for a small-model PC-relative call relocation. Important symbols are `foo`, `main`, and label `insn1`, where `callq foo` is checked via `decode_operand(insn1, 0) = foo - next_pc(insn1)`. Dependencies/integration: `llvm-mc` emits the object and `llvm-rtdyld -check` validates relocation encoding. Risks/study notes: intentionally narrow scope; useful as the simplest branch-relocation sanity check.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/ELF_x86-64_debug_frame.s`
Purpose: tests RuntimeDyld treatment of `.debug_frame` rather than executable text. Symbol `foo` is wrapped in CFI directives, `.cfi_sections .debug_frame` forces emission there, and checks assert section address zero plus relocated FDE CIE offset zero. Dependencies/integration: `llvm-mc` and `llvm-rtdyld` on Linux ELF. Risks/study notes: this is about debug-section relocation policy, not unwinding at runtime.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/ELF_x86-64_none.yaml`
Purpose: regression test that `llvm-rtdyld` tolerates `R_X86_64_NONE`. Configuration is explicit YAML ELF object structure: `.text`, `.rela.text` with one relocation of type `R_X86_64_NONE`, and a global `_main`. Dependencies/integration: `yaml2obj` synthesizes the object, `llvm-rtdyld -printline` must not abort. Risks/study notes: no semantic execution check exists; it only guards against loader crashes on no-op relocations.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/ELF_x86_64_StubBuf.s`
Purpose: checks code-section allocation sizing for a Mach-O-produced object consumed by RuntimeDyld in ELF mode. Important symbol `_f` calls external `_g` three times; the `CHECK` line expects `allocateCodeSection(Size = 42, Alignment = 16, SectionName = __text)`, so the real subject is stub-buffer/accounting behavior. Dependencies/integration: `llvm-mc` assembles Mach-O syntax, `llvm-rtdyld -print-alloc-requests` plus `-dummy-extern _g=196608` drives the test. Risks/study notes: verifies allocation request shape, not resolved-call execution.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/Inputs/ELF_STT_FILE_FILE.s`
Purpose: assembler input for symbol-table classification around file-like names. It emits `.file "foo.c"` and a global symbol literally named `bar.c:`. Dependencies/integration: likely consumed by a companion symbol-type test elsewhere; here the visible role is to provoke `STT_FILE` vs regular symbol handling. Risks/study notes: symbol names containing dots are deliberate and are the only meaningful content.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/Inputs/ELF_STT_FILE_GLOBAL.s`
Purpose: companion input for symbol-table edge cases, creating a global symbol named `foo.c`. Dependencies/integration: intended to contrast with true `.file` metadata in another test. Risks/study notes: tiny but ABI-relevant because it checks that a dot-containing global is not conflated with file symbols.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/MachO_empty_ehframe.s`
Purpose: verifies RuntimeDyld does not fail on an empty Mach-O `__eh_frame` section. Configuration is just `.section __TEXT,__eh_frame` and `.macosx_version_min`. Dependencies/integration: `llvm-mc` builds Mach-O, `llvm-rtdyld -verify` loads it. Risks/study notes: pure crash-resistance coverage; no content relocation is exercised.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/MachO_i386_DynNoPIC_relocations.s`
Purpose: broad i386 Mach-O relocation test covering section-difference, vanilla, scattered, stubs, non-lazy pointers, and common/zerofill symbols. Important symbols are `bar`, `tmp0$pb`, `inst1`/`inst2`/`inst3`, `bling$stub`, `x$non_lazy_ptr`, `x`, `bling`, and `y`; the initial `.long 4` intentionally moves the tested section off zero. Dependencies/integration: `llvm-mc` and `llvm-rtdyld -check` on `i386-apple-macosx10.4`. Risks/study notes: dense Mach-O-specific syntax makes it a good reference for relocation forms, but it validates encoded addends rather than functional execution.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/MachO_i386_eh_frame.s`
Purpose: verifies `__eh_frame` relocation for i386 Mach-O CFI. Important symbols are `bar`, `main`, and the `.cfi_*` labels; checks assert that the FDE PC-begin field resolves to `main` and that the range length is `0x9` after mapping `__text` to `0x2000`. Dependencies/integration: `llvm-mc` and `llvm-rtdyld` with `-map-section`. Risks/study notes: focused on unwind metadata correctness, not call behavior.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/MachO_x86-64_PIC_relocations.s`
Purpose: comprehensive Mach-O x86_64 PIC relocation suite. Important symbols include `foo`, `main`, `x`, `y`, `eh_frame_test`, dummy externs `ds1`/`ds2`, absolute `abssym`, and subtractor targets `z3a`-`z3d`, `z4`, `z5`, `Lanondiff_1`, `Lanondiff_2`; checks cover PC-relative calls/loads, GOT entries, `__eh_frame`, dummy-extern bypass, absolute symbols, and subtractor relocations. Dependencies/integration: `llvm-mc`, `llvm-rtdyld`, Mach-O triple, and `-dummy-extern` inputs. Risks/study notes: high-value coverage for multiple relocation classes in one file; the distinction between relocations that should apply and the `0xffffffffffffffff` bypass case is especially worth studying.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/TLS.s`
Purpose: execution test for many x86_64 ELF TLS models under RuntimeDyld. Important symbols are `_main`, local `.tdata` objects `tls_foo`/`tls_bar`, external `external_tls_var`, and calls to `__tls_get_addr`; the code checks Local Exec, Initial Exec, Local Dynamic, and Global Dynamic in small and large code models, returning distinct failure codes. Dependencies/integration: `split-file`, `llvm-mc`, and `llvm-rtdyld -execute` on Linux. Risks/study notes: strong integration coverage for TLS relocation lowering; `_GLOBAL_OFFSET_TABLE_` and `@pltoff` usage show how large-model TLS access is encoded.

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/lit.local.cfg`
Purpose: per-directory lit gate for X86 RuntimeDyld tests. Configuration simply disables the subtree unless `"X86"` is present in `config.root.targets`. Dependencies/integration: lit configuration layer. Risks/study notes: no source logic beyond target gating.

## `sources/llvm-project/llvm/test/ExecutionEngine/lit.local.cfg`
Purpose: top-level ExecutionEngine test gating. It disables tests on native targets `Sparc` and `Hexagon`, on non-native/cross builds, and on `zos` triples. Dependencies/integration: lit config controls suite eligibility before individual tests run. Risks/study notes: important for understanding missing coverage on unsupported hosts.

## `sources/llvm-project/llvm/test/FileCheck/CMakeLists.txt`
Purpose: defines the `check-llvm-filecheck` lit test suite in CMake. Important configuration is `add_lit_testsuite`, `EXCLUDE_FROM_CHECK_ALL`, and dependency on `${LLVM_TEST_DEPENDS_COMMON}`. Dependencies/integration: hooks FileCheck tests into LLVM’s CMake-driven test graph. Risks/study notes: intentionally thin; if suite wiring breaks, this file is the entry point.

## `sources/llvm-project/llvm/test/FileCheck/lit.local.cfg`
Purpose: custom lit setup for FileCheck tests. Important configuration sets `ShTest(execute_external=False)` for portability and defines `%ProtectFileCheckOutput` as `env -u FILECHECK_OPTS`, with extensive inline documentation explaining when FileCheck environment output can perturb expected results. Dependencies/integration: lit plus shell substitution semantics. Risks/study notes: the long comment is operationally important; it documents a subtle test-hygiene contract rather than implementation logic.

## `sources/llvm-project/llvm/test/Frontend/HLSL/lit.local.cfg`
Purpose: gates HLSL frontend tests on backend availability. Configuration requires either `"DirectX"` or `"SPIRV"` in `config.root.targets`. Dependencies/integration: lit target filtering. Risks/study notes: minimal but explains why HLSL tests may disappear on certain builds.

## `sources/llvm-project/llvm/test/Instrumentation/AddressSanitizer/AMDGPU/lit.local.cfg`
Purpose: gates AddressSanitizer AMDGPU tests. Configuration disables the directory unless `"AMDGPU"` is in `config.root.targets`. Dependencies/integration: lit target filtering. Risks/study notes: none beyond suite visibility.

## `sources/llvm-project/llvm/test/Instrumentation/AddressSanitizer/X86/asm_mov_no_instrumentation.s`
Purpose: ensures inline/handwritten `mov` assembly is not instrumented with ASan runtime checks. Important symbol is `mov1b`; `CHECK-NOT` asserts no calls to `__asan_report_load1@PLT` or `__asan_report_store1@PLT` appear around the raw `movb` instructions. Dependencies/integration: `llvm-mc` output piped through `FileCheck`, X86/Linux triple, SSE2 corei7 settings. Risks/study notes: this is negative instrumentation coverage; it guards against over-instrumenting assembly blocks.

## `sources/llvm-project/llvm/test/Instrumentation/AddressSanitizer/X86/lit.local.cfg`
Purpose: target gate for X86 ASan tests. It marks the subtree unsupported unless `"X86"` is enabled. Dependencies/integration: lit config only. Risks/study notes: none.

## `sources/llvm-project/llvm/test/Instrumentation/InstrProfiling/X86/lit.local.cfg`
Purpose: target gate for X86 InstrProfiling tests. Configuration requires `"X86"` in `config.root.targets`. Dependencies/integration: lit config only. Risks/study notes: none.

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/bad_function_regex.json`
Purpose: negative config fixture for the Instrumentor tests, specifically an invalid `function_regex`. Important config is `runtime_prefix="__instrumentor_"`, `function_regex="**!%*@*"`, and minimal pre/post load/store hooks with `id` toggles. Dependencies/integration: consumed by an Instrumentor config parser/validator test elsewhere. Risks/study notes: useful for parser-error coverage; the rest of the structure stays valid to isolate regex failure.

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/bad_rt_config.json`
Purpose: negative fixture for runtime-stub configuration, using `runtime_stubs_file="."` plus a rich load/store schema. Important symbols are the many parameter flags like `pointer.replace`, `value.replace`, and metadata fields, which together approximate a full config while making the runtime stub path suspicious. Dependencies/integration: parser/validator test input. Risks/study notes: because most fields are valid, failures should point at runtime-stub path handling rather than shape parsing.

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/counters_config.json`
Purpose: small counter-style instrumentation config. Important config enables pre-load IDs, disables pre-store IDs, and enables post load/store IDs under runtime prefix `__instrumentor_`. Dependencies/integration: likely used to verify lightweight call emission rather than full value plumbing. Risks/study notes: a good minimal baseline for understanding how per-instruction hooks are toggled.

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/custom_config.json`
Purpose: custom runtime-prefix fixture. Important config changes `runtime_prefix` to `__custom_` and enables only post-load/post-store hooks. Dependencies/integration: tests namespace customization of generated runtime API names. Risks/study notes: sparse config implies unspecified options fall back to defaults.

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/default_config.json`
Purpose: canonical full Instrumentor schema example. Important configuration spans global toggles (`runtime_prefix`, `runtime_stubs_file`, target/function regexes, demangling, host/GPU enablement) plus module/global/function/instruction pre/post hook schemas with `enabled`, `filter`, field-selection flags, and `.replace` capabilities. Dependencies/integration: this is the richest visible specification for what the Instrumentor can emit. Risks/study notes: treat it as the reference contract; the presence of both descriptive keys and boolean field selectors suggests config-driven API/stub generation.

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/function_regex.json`
Purpose: config fixture for selective instrumentation by function name. Important config sets `function_regex="foo|baz"` while enabling the same compact pre/post load/store hooks as `counters_config.json`. Dependencies/integration: parser/runtime-selection tests. Risks/study notes: useful to compare with `bad_function_regex.json` and multi-config cases.

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/load_store_config.json`
Purpose: focused load/store instrumentation config with rich argument capture and replacement. Important fields enable `pointer`, `pointer_as`, `value`/`value.replace`, `value_size`, `alignment`, `value_type_id`, atomic metadata, and explicitly disable `base_pointer_info`; there are no IDs here. Dependencies/integration: likely used to test generated hook signatures for memory operations specifically. Risks/study notes: good study sample for the difference between pre-hook pointer replacement and post-hook value replacement.

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/load_store_noreplace_config.json`
Purpose: variant of the load/store config where mutation paths are disabled. Important differences from `load_store_config.json` are `pointer.replace=false` and `value.replace=false`. Dependencies/integration: lets tests distinguish observation-only hooks from rewrite-capable hooks. Risks/study notes: compare directly against the replace-enabled version to see what parts of the runtime ABI are conditional.

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/multi_config_1.json`
Purpose: one fragment of a multi-config merge/stacking test. Important config sets `runtime_prefix="__c1_"`, `function_regex="foo"`, and only pre-load instrumentation with IDs. Dependencies/integration: intended to be composed with the other `multi_config_*` files. Risks/study notes: by itself it is intentionally incomplete.

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/multi_config_2.json`
Purpose: second fragment in the multi-config series. Important config sets `runtime_prefix="__c2_"`, `function_regex="bar"`, and only pre-store instrumentation without IDs. Dependencies/integration: merge/selection behavior with other fragments is the likely target. Risks/study notes: minimal scope isolates store-side behavior.

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/multi_config_3.json`
Purpose: third multi-config fragment. Important config sets `runtime_prefix="__c3_"`, `function_regex="baz"`, and only post-load instrumentation with IDs. Dependencies/integration: complements configs 1/2/4 for combined behavior tests. Risks/study notes: this isolates post-event load emission.

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/multi_config_4.json`
Purpose: fourth multi-config fragment, broader than the others. Important config sets `runtime_prefix="__c4_"`, `function_regex="foo|baz"`, and enables post load/store hooks with IDs. Dependencies/integration: likely exercises precedence or aggregation when overlapping function regexes exist. Risks/study notes: overlap with configs 1 and 3 makes ordering/merge semantics the interesting part.

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/rt_config.json`
Purpose: runtime-stub generation config. Important configuration is `runtime_stubs_file="rt.c"` under the default instrumentor prefix, plus rich pre/post load/store schemas including replaceable pointer/value fields and IDs. Dependencies/integration: intended to test emitting a companion runtime source file, not just IR instrumentation decisions. Risks/study notes: compare with `bad_rt_config.json` for expected-valid vs invalid stub output settings.

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/test_filter_config.json`
Purpose: exercises expression-based filtering on instruction hooks. Important config uses `filter` expressions such as `atomicity_ordering>0` and `atomicity_ordering==5 || is_volatile==1`, while only exposing fields needed by those predicates and the runtime call. Dependencies/integration: tests filter parser/evaluator plus field-availability plumbing. Risks/study notes: good reference for numeric/boolean filter syntax.

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/test_filter_config_bad.json`
Purpose: negative filter fixture. Important config enables `function_pre.function` with `filter="unknown>0"`, referencing an unavailable property. Dependencies/integration: parser/semantic validation test input. Risks/study notes: isolates unknown-identifier handling in filter expressions.

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/test_filter_errors.json`
Purpose: negative fixture for multiple filter syntax/typing failures. Important config includes `atomicity_ordering==5 && sync_scope_id` and an unterminated string literal `name=="unterminated`, both with enough enabled fields to make the errors attributable to expression parsing. Dependencies/integration: filter error diagnostics coverage. Risks/study notes: combines boolean-vs-integer misuse and lexer/parser failure in one file.

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/test_filter_parentheses_config.json`
Purpose: tests filter precedence and parentheses grouping. Important expressions are `(atomicity_ordering>3 || atomicity_ordering==0) && is_volatile==0` and `atomicity_ordering>1 || (is_volatile==1 && atomicity_ordering==0)`. Dependencies/integration: filter evaluator coverage with explicit grouping. Risks/study notes: valuable when reasoning about whether the filter language follows C-like precedence.

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/test_filter_pointer_error.json`
Purpose: negative pointer-filter fixture. Important config sets `filter="pointer!=foo"` while only enabling `pointer`, implying an invalid comparison against a non-null symbolic token. Dependencies/integration: filter type-checking/constant parsing tests. Risks/study notes: meant to contrast with the valid `pointer!=null` config.

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/test_filter_pointer_null_config.json`
Purpose: positive pointer-null filtering fixture. Important config applies `filter="pointer!=null"` to both load and store post-hooks, with only pointer and ID enabled. Dependencies/integration: tests pointer-aware filter semantics and null literal handling. Risks/study notes: lean config makes null comparison behavior the sole topic.

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/test_filter_strings_config.json`
Purpose: string-method filter fixture on function names. Important config disables demangling and uses `filter="name.startswith(\"test_\")"` in `function_pre.function`, exposing only `name` and `id`. Dependencies/integration: tests string operations in the filter language. Risks/study notes: demangling is disabled so the filter sees raw symbol names.

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/test_malformed_filter.json`
Purpose: malformed-expression negative fixture. Important config uses `filter="atomicity_ordering >"` on a post-load hook. Dependencies/integration: parser diagnostic coverage. Risks/study notes: this isolates plain syntax failure without type complications.

## `sources/llvm-project/llvm/test/JitListener/lit.local.cfg`
Purpose: gates JitListener tests on Intel JIT events support and sets a compatibility environment variable. Important config requires `config.root.llvm_use_intel_jitevents` and exports `INTEL_JIT_BACKWARD_COMPATIBILITY=1`. Dependencies/integration: lit config plus process environment. Risks/study notes: environment mutation matters for reproducing listener behavior.

## `sources/llvm-project/llvm/test/LTO/AArch64/lit.local.cfg`
Purpose: AArch64-specific LTO test gate. It marks the directory unsupported unless `"AArch64"` is present. Dependencies/integration: lit config only. Risks/study notes: none.

## `sources/llvm-project/llvm/test/LTO/ARM/lit.local.cfg`
Purpose: ARM-specific LTO test gate. Requires `"ARM"` in configured targets. Dependencies/integration: lit config only. Risks/study notes: none.

## `sources/llvm-project/llvm/test/LTO/PowerPC/lit.local.cfg`
Purpose: PowerPC-specific LTO test gate. Requires `"PowerPC"` in configured targets. Dependencies/integration: lit config only. Risks/study notes: none.

## `sources/llvm-project/llvm/test/LTO/RISCV/lit.local.cfg`
Purpose: RISCV-specific LTO test gate. Requires `"RISCV"` in configured targets. Dependencies/integration: lit config only. Risks/study notes: none.

## `sources/llvm-project/llvm/test/LTO/Resolution/X86/lit.local.cfg`
Purpose: X86-specific LTO resolution test gate. Requires `"X86"` in configured targets. Dependencies/integration: lit config only. Risks/study notes: none.

## `sources/llvm-project/llvm/test/LTO/X86/Inputs/bcsection.macho.s`
Purpose: Mach-O input for bitcode-section discovery tests. Important sections are a deliberately wrong `__FOO,__bitcode` with the string `"Wrong Section"` and the real `__LLVM,__bitcode` containing `llvm.lto.section.bc` via `.incbin`. Dependencies/integration: consumed by LTO X86 tests that validate section-name recognition. Risks/study notes: the wrong section is intentional negative bait.

## `sources/llvm-project/llvm/test/LTO/X86/Inputs/bcsection.s`
Purpose: ELF-style bitcode-section input. It creates a `.llvmbc` section and embeds `bcsection.bc`. Dependencies/integration: used by X86 LTO tests for section-based bitcode loading. Risks/study notes: single-purpose fixture.

## `sources/llvm-project/llvm/test/LTO/X86/Inputs/llvm.lto.section.s`
Purpose: alternate ELF bitcode-section input using `.llvm.lto`. Dependencies/integration: complements `.llvmbc` tests and likely covers newer/alternate section naming. Risks/study notes: useful for section-name compatibility checks.

## `sources/llvm-project/llvm/test/LTO/X86/lit.local.cfg`
Purpose: X86-specific LTO directory gate. Requires `"X86"` in `config.root.targets`. Dependencies/integration: lit config only. Risks/study notes: none.

## `sources/llvm-project/llvm/test/MC/AArch64/CMPBR/cmpbr-diagnostics.s`
Purpose: negative assembler diagnostics for the AArch64 `cmpbr` extension. Important content spans many compare-and-branch mnemonics (`cbgt`, `cblt`, `cbge`, `cbhi`, `cblo`, `cbhs`, `cbeq`, `cbne`, `cbh*`, `cbb*`) with checks for three error classes: invalid/unenodable branch offsets, invalid operands, and out-of-range immediate compare values. Dependencies/integration: `llvm-mc` with `-mattr=+cmpbr` piped to `FileCheck`. Risks/study notes: the breadth is the point; it documents expected diagnostic wording for nearly the full mnemonic family.

## `sources/llvm-project/llvm/test/MC/AArch64/CMPBR/cmpbr.s`
Purpose: positive encoding/disassembly test for `cmpbr`. Important symbols are the instruction families themselves, covering register and immediate forms across `cbgt/cbge/cbhi/cbhs/cbeq/cbne/cblt/cblo`, plus halfword and byte variants `cbh*`/`cbb*`; each case checks encoding, pretty-printed disassembly, gating error without `+cmpbr`, and unknown decoding when the feature is off. Dependencies/integration: `llvm-mc`, `llvm-objdump`, and feature toggling via `-mattr`. Risks/study notes: this is the main opcode map for the extension.

## `sources/llvm-project/llvm/test/MC/AArch64/CMPBR/cmpbr_aliases-diagnostics.s`
Purpose: negative diagnostics for alias mnemonics layered on `cmpbr`. Important aliases are `cbge`, `cbhs`, `cble`, and `cbls`, with checks focused on the alias-specific immediate ranges (`[1,64]` or `[-1,62]`) and an operand-kind mismatch case. Dependencies/integration: `llvm-mc -mattr=+cmpbr`. Risks/study notes: shows that aliases rewrite immediates, so their legal ranges differ from the base forms.

## `sources/llvm-project/llvm/test/MC/AArch64/CMPBR/cmpbr_aliases.s`
Purpose: positive alias canonicalization test. Important content shows aliases like `cbble`, `cbblo`, `cbhls`, `cbge`, `cble`, `cbls`, and `cblt` re-encoding to canonical `cbb*`, `cbh*`, or base `cb*` instructions, sometimes swapping operand order or adjusting immediates by one. Dependencies/integration: `llvm-mc --show-encoding --show-inst` with `+cmpbr`. Risks/study notes: this file is the clearest statement of alias lowering semantics.

## `sources/llvm-project/llvm/test/MC/AArch64/CMPBR/cmpbr_lbl.s`
Purpose: relocation/fixup test for label operands in `cmpbr` instructions. Important symbol `lbl` sits at offset 4 after an initial `nop`, and every instruction checks `fixup_aarch64_pcrel_branch9` plus encoding/disassembly/unknown-feature behavior. Dependencies/integration: `llvm-mc`, `llvm-objdump`, `FileCheck`. Risks/study notes: useful for separating immediate-encoded forms from branch-fixup forms in the assembler.

## `sources/llvm-project/llvm/test/MC/AArch64/CSSC/abs_32.s`
Purpose: positive test for 32-bit CSSC `abs`. Important cases cover regular registers and `wzr`, with checks for encoding, disassembly, and the expected “instruction requires: cssc” error when feature support is absent. Dependencies/integration: `llvm-mc`, `llvm-objdump`, `-mattr=+v9.4a`. Risks/study notes: minimal opcode coverage; the real subject is feature-gated scalar CSSC support.

## `sources/llvm-project/llvm/test/MC/AArch64/CSSC/abs_64.s`
Purpose: 64-bit counterpart to `abs_32.s`. Important cases are `abs x*, x*` and `xzr`. Dependencies/integration: same CSSC toolchain flow as the 32-bit file. Risks/study notes: compare encoding high bit differences against the 32-bit forms.

## `sources/llvm-project/llvm/test/MC/AArch64/CSSC/cnt_32.s`
Purpose: positive CSSC test for 32-bit `cnt`. Important cases span `w0`, `w21`, `w23`, and `wzr`, with feature-gating diagnostics mirrored from other CSSC files. Dependencies/integration: `llvm-mc`/`llvm-objdump`, `+v9.4a`. Risks/study notes: scalar `cnt` here is not the vector AdvSIMD mnemonic; context comes entirely from opcode/feature space.

## `sources/llvm-project/llvm/test/MC/AArch64/CSSC/cnt_64.s`
Purpose: 64-bit scalar CSSC `cnt` coverage. Important cases mirror the 32-bit file with `x` registers and `xzr`. Dependencies/integration: same as above. Risks/study notes: paired with `cnt_32.s` to ensure width-specific encodings.

## `sources/llvm-project/llvm/test/MC/AArch64/CSSC/ctz_32.s`
Purpose: positive CSSC test for 32-bit `ctz`. Important cases cover a few registers plus `wzr`, with encoding and feature gating checks. Dependencies/integration: standard CSSC MC/disassembly harness. Risks/study notes: complements `cnt` and `abs` in the scalar bit-manipulation subset.

## `sources/llvm-project/llvm/test/MC/AArch64/CSSC/ctz_64.s`
Purpose: 64-bit scalar CSSC `ctz` coverage. Important cases mirror the 32-bit file in `x` register width. Dependencies/integration: same harness. Risks/study notes: useful to compare with `ctz_32.s` for opcode-width transitions.

## `sources/llvm-project/llvm/test/MC/AArch64/CSSC/smax_32_imm.s`
Purpose: tests 32-bit immediate form of CSSC `smax`. Important cases include edge immediates `#0`, `#85`, `#59`, and `#-1`; `--print-imm-hex=false` keeps textual expectations decimal. Dependencies/integration: `llvm-mc`, `llvm-objdump`, CSSC gating. Risks/study notes: this file documents signed immediate acceptance, including `-1`.

## `sources/llvm-project/llvm/test/MC/AArch64/CSSC/smax_32_reg.s`
Purpose: tests 32-bit register form of CSSC `smax`. Important cases cover same-register, mixed-register, and `wzr` encodings. Dependencies/integration: standard CSSC harness. Risks/study notes: pair with the immediate file to separate the two encodings.

## `sources/llvm-project/llvm/test/MC/AArch64/CSSC/smax_64_imm.s`
Purpose: 64-bit immediate `smax` coverage. Important cases mirror the 32-bit file and also check `CHECK-UNKNOWN` when disassembled without the feature. Dependencies/integration: CSSC harness with `--print-imm-hex=false`. Risks/study notes: the explicit unknown-decoding checks make this slightly stronger than some sibling files.

## `sources/llvm-project/llvm/test/MC/AArch64/CSSC/smax_64_reg.s`
Purpose: 64-bit register `smax` coverage. Important cases are `x0/x0/x0`, mixed registers, and `xzr`. Dependencies/integration: standard CSSC MC/disassembly flow. Risks/study notes: straightforward encoding matrix.

## `sources/llvm-project/llvm/test/MC/AArch64/CSSC/smin_32_imm.s`
Purpose: 32-bit immediate CSSC `smin` coverage. Important cases test zero, positive, and `-1` immediates. Dependencies/integration: standard CSSC harness with decimal-immediate printing. Risks/study notes: good mirror against `smax_32_imm.s` for opcode differences.

## `sources/llvm-project/llvm/test/MC/AArch64/CSSC/smin_32_reg.s`
Purpose: 32-bit register CSSC `smin` coverage. Important cases mirror the `smax` register file. Dependencies/integration: same harness. Risks/study notes: compare encodings against `smax_32_reg.s` to see the function field change.

## `sources/llvm-project/llvm/test/MC/AArch64/CSSC/smin_64_imm.s`
Purpose: 64-bit immediate CSSC `smin` coverage. Important cases mirror the 32-bit immediate file across `x` registers. Dependencies/integration: CSSC harness. Risks/study notes: another signed-immediate reference.

## `sources/llvm-project/llvm/test/MC/AArch64/CSSC/smin_64_reg.s`
Purpose: 64-bit register CSSC `smin` coverage. Important cases are mixed-register and `xzr` forms. Dependencies/integration: standard CSSC harness. Risks/study notes: minimal and symmetric with the other scalar min/max files.

## `sources/llvm-project/llvm/test/MC/AArch64/CSSC/umax_32_imm.s`
Purpose: 32-bit immediate CSSC `umax` coverage. Important immediates are unsigned-looking values including the max `#255`, showing unsigned immediate space. Dependencies/integration: standard CSSC harness with decimal formatting. Risks/study notes: contrasts with signed min/max files where `-1` is legal.

## `sources/llvm-project/llvm/test/MC/AArch64/CSSC/umax_32_reg.s`
Purpose: 32-bit register CSSC `umax` coverage. Important cases mirror the signed register min/max files but for unsigned max. Dependencies/integration: standard CSSC harness. Risks/study notes: compare with `smax_32_reg.s` for opcode class differences only.

## `sources/llvm-project/llvm/test/MC/AArch64/CSSC/umax_64_imm.s`
Purpose: 64-bit immediate CSSC `umax` coverage. Important cases mirror the 32-bit file with `x` registers and `#255`; unknown-decoding checks are present. Dependencies/integration: CSSC harness. Risks/study notes: feature-off disassembly behavior is explicitly asserted.

## `sources/llvm-project/llvm/test/MC/AArch64/CSSC/umax_64_reg.s`
Purpose: 64-bit register CSSC `umax` coverage. Important cases are standard mixed registers and `xzr`. Dependencies/integration: standard harness. Risks/study notes: simple opcode confirmation.

## `sources/llvm-project/llvm/test/MC/AArch64/CSSC/umin_32_imm.s`
Purpose: 32-bit immediate CSSC `umin` coverage. Important immediates include `#0`, `#85`, `#59`, and `#255`. Dependencies/integration: standard CSSC harness. Risks/study notes: unsigned immediate behavior mirrors `umax_32_imm.s`.

## `sources/llvm-project/llvm/test/MC/AArch64/CSSC/umin_32_reg.s`
Purpose: 32-bit register CSSC `umin` coverage. Important cases mirror other register-form CSSC files. Dependencies/integration: same harness. Risks/study notes: compare against `umax_32_reg.s` for opcode field differences.

## `sources/llvm-project/llvm/test/MC/AArch64/CSSC/umin_64_imm.s`
Purpose: 64-bit immediate CSSC `umin` coverage. Important cases mirror the 32-bit file across `x` registers. Dependencies/integration: standard CSSC harness. Risks/study notes: another unsigned-immediate reference point.

## `sources/llvm-project/llvm/test/MC/AArch64/CSSC/umin_64_reg.s`
Purpose: 64-bit register CSSC `umin` coverage. Important cases cover same-register, mixed-register, and `xzr`. Dependencies/integration: standard CSSC harness. Risks/study notes: closes out the scalar min/max matrix.

## `sources/llvm-project/llvm/test/MC/AArch64/CheckDataSymbol.s`
Purpose: verifies that the assembler emits an AArch64 `$d` data symbol in `.text` when data follows code. Important content is just `nop` then `.zero 4`; `llvm-readobj --symbols` is checked for a local `$d` symbol at value `0x4`. Dependencies/integration: `llvm-mc` and `llvm-readobj`. Risks/study notes: small but ABI-relevant for mapping symbols and mixed code/data disassembly.

## `sources/llvm-project/llvm/test/MC/AArch64/ELF_ARM64_large-relocations.s`
Purpose: tests large-code-model `.eh_frame` relocation on AArch64, including big-endian. Important symbol `g` is a trivial function with CFI, and the `rtdyld-check` computes the FDE PC-begin field relative to `.eh_frame` when `.text` is mapped to `0xffff000000000000`. Dependencies/integration: `llvm-mc -large-code-model`, `llvm-rtdyld`, both LE and BE triples. Risks/study notes: a focused relocation stress test for huge addresses rather than function behavior.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/directive-arch-negative.s`
Purpose: negative test for `.arch` feature toggling around FP8-related subfeatures. Important configuration flips `+fp8`, `+faminmax`, `+fp8fma`, `+ssve-fp8fma`, `+fp8dot2`, `+fp8dot4`, `+lut`, and `+sme-lutv2` off again before emitting one instruction from each class, expecting feature-required errors. Dependencies/integration: `llvm-mc` asm output with `FileCheck`. Risks/study notes: this is about directive-driven feature state, not opcode syntax.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/directive-arch.s`
Purpose: positive counterpart to the previous file. Important configuration enables each FP8-related feature via `.arch`, emits a representative instruction, then disables it again. Dependencies/integration: `llvm-mc` textual assembly output. Risks/study notes: useful as a feature-to-instruction map for the FP8 family.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/dot-diagnostic.s`
Purpose: negative diagnostics for FP8 `fdot` vector and indexed forms. Important error classes are wrong element sizes, invalid vector qualifiers, restricted indexed source register range (`v0`-`v15`), and out-of-range lane indices for 2-byte and 4-byte lane forms. Dependencies/integration: `llvm-mc -mattr=+fp8dot2,+fp8dot4`. Risks/study notes: documents the operand-shape contract more explicitly than the positive file.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/dot.s`
Purpose: positive encoding/disassembly test for FP8 dot-product instructions. Important forms are vector `fdot` producing half or single precision accumulators and indexed-lane variants; checks also ensure the two feature bits gate the correct subsets (`fp8dot2` vs `fp8dot4`). Dependencies/integration: `llvm-mc`, `llvm-objdump`, feature toggling. Risks/study notes: separate the half-accumulator and single-accumulator forms; they belong to different feature names.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/faminmax-diagnostics.s`
Purpose: negative diagnostics for FP8 `famax`/`famin`. Important failures are wrong vector widths and element-type mismatches across half/single/double variants. Dependencies/integration: `llvm-mc -mattr=+faminmax`. Risks/study notes: tight operand validation reference for this instruction family.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/faminmax.s`
Purpose: positive encoding/disassembly test for vector FP8 `famax` and `famin` across `.4h/.8h/.2s/.4s/.2d`. Important checks cover feature gating, unknown decoding without `+faminmax`, and round-trip re-encoding. Dependencies/integration: `llvm-mc`, `llvm-objdump`. Risks/study notes: broad matrix; best file for opcode coverage of this feature.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/fmmla-diagnostics.s`
Purpose: negative diagnostics for FP8 matrix multiply-accumulate `fmmla`. Important failures include wrong accumulator widths, invalid vector qualifiers, wrong source element types, and accidental fallback to `f16mm` requirements. Dependencies/integration: `llvm-mc -mattr=+f8f16mm,+f8f32mm`. Risks/study notes: shows that FP8 MM and FP16 MM are distinct feature gates even with similar mnemonic shape.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/fmmla.s`
Purpose: positive encoding/disassembly test for FP8 `fmmla`. Important forms are `fmmla v0.8h, v1.16b, v2.16b` and `fmmla v0.4s, v1.16b, v2.16b`, each tied to a different feature (`f8f16mm` vs `f8f32mm`). Dependencies/integration: `llvm-mc`, `llvm-objdump`, feature toggling. Risks/study notes: very compact but clearly separates the two matrix-accumulator widths.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/luti2-diagnostics.s`
Purpose: negative diagnostics for vector `luti2`. Important failures are bad lane indices and mismatched vector suffixes between result/table/input lanes. Dependencies/integration: `llvm-mc -mattr=+lut`. Risks/study notes: handy reference for lane ranges: `[0,3]` for `.16b`, `[0,7]` for `.8h`.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/luti2.s`
Purpose: positive encoding/disassembly test for vector `luti2`. Important forms cover `.16b` and `.8h` variants with explicit lane indices, plus feature-gating and unknown decoding. Dependencies/integration: `llvm-mc`, `llvm-objdump`, `+lut`. Risks/study notes: useful for opcode layout of LUT instructions outside SME.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/luti4-diagnostics.s`
Purpose: negative diagnostics for vector `luti4`. Important failures cover lane ranges, non-consecutive table vector lists, and invalid suffix combinations. Dependencies/integration: `llvm-mc -mattr=+lut`. Risks/study notes: `luti4` accepts either one `.16b` table vector or two `.8h` vectors; the invalid cases make that contract clear.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/luti4.s`
Purpose: positive encoding/disassembly test for vector `luti4`. Important forms cover `.16b` and `.8h` variants, including two-vector halfword tables. Dependencies/integration: `llvm-mc`, `llvm-objdump`, `+lut`. Risks/study notes: compare with `luti2.s` to see how the opcode changes for 2-entry vs 4-entry lookup semantics.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/miscellaneous-fp8-diagnostics.s`
Purpose: large negative suite for assorted FP8 conversions and `fscale`. Important mnemonics are `bf1cvtl`, `bf1cvtl2`, `bf2cvtl`, `bf2cvtl2`, `f1cvtl`, `f1cvtl2`, `f2cvtl`, `f2cvtl2`, `fcvtn`, `fcvtn2`, and `fscale`; failures focus on wrong element widths and operand kinds. Dependencies/integration: `llvm-mc -mattr=+fp8`. Risks/study notes: this file effectively specifies valid operand shapes by negation.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/miscellaneous-fp8.s`
Purpose: positive encoding/disassembly matrix for a broad FP8 instruction set beyond dot/FMA. Important coverage includes BF1/BF2/F1/F2 widen-converts, `fcvtn`/`fcvtn2` packing to FP8, and vector `fscale` across half/single/double widths. Dependencies/integration: `llvm-mc`, `llvm-objdump`, `+fp8`. Risks/study notes: this is the main positive reference for “miscellaneous” FP8 opcodes.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/mla-diagnostic.s`
Purpose: negative diagnostics for FP8 fused multiply-add families `fmlalb`, `fmlalt`, and `fmlall*`. Important failures cover wrong vector widths, bad indexed source register restrictions (`v0`-`v7` for some forms), and lane ranges `[0,15]`. Dependencies/integration: `llvm-mc -mattr=fp8fma`. Risks/study notes: distinguishes narrow-accumulator MLA from wide-accumulator MLALL forms.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/mla.s`
Purpose: positive encoding/disassembly test for FP8 MLA/MLALL vector and indexed forms. Important mnemonics are `fmlalb`, `fmlalt`, `fmlallbb`, `fmlallbt`, `fmlalltb`, and `fmlalltt`; checks cover feature gating, unknown decoding, and varied lane-indexed forms. Dependencies/integration: `llvm-mc`, `llvm-objdump`, `+fp8fma`. Risks/study notes: the `bb/bt/tb/tt` suffixes encode source-half selection and are the main thing to track.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/system-regs.s`
Purpose: verifies recognition of new FP8-related system registers. Important symbols are `FPMR` and `ID_AA64FPFR0_EL1` in `mrs`/`msr` instructions, with exact encodings checked. Dependencies/integration: `llvm-mc` and `llvm-objdump`. Risks/study notes: no feature gating is visible here; it is straight system-register name mapping coverage.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/cvt-diagnostics.s`
Purpose: negative diagnostics for SME2 FP8 conversion instructions operating on SVE vector lists. Important mnemonics are `f1cvt`, `f1cvtl`, `bf1cvt`, `bf1cvtl`, `bf2cvt`, `bf2cvtl`, `f2cvt`, `f2cvtl`, `fcvt`, `fcvtn`, and `bfcvt`; failures cover malformed vector-list syntax, element-width mismatches, invalid list alignment/multiplicity, and wrong operand kinds. Dependencies/integration: `llvm-mc -mattr=+sme2,+fp8`. Risks/study notes: this file is the best visible spec for SME2 vector-list constraints like “first vector is a multiple of 2/4.”

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/cvt.s`
Purpose: positive encoding/disassembly test for SME2 FP8 convert instructions on SVE vector lists. Important coverage spans list-to-list expands (`f1cvt`, `bf1cvt`, `bf2cvt`, `f2cvt` and `...l` forms) and list-to-vector packing (`fcvt`, `fcvtn`, `bfcvt`). Dependencies/integration: `llvm-mc`, `llvm-objdump`, `+sme2,+fp8`. Risks/study notes: the instruction family is list-oriented rather than lane-oriented; operand grouping is the central concept.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/dot-diagnostics.s`
Purpose: extensive negative diagnostics for SME FP8 dot-product instructions on ZA tiles. Important mnemonics are `fdot`, `fvdot`, `fvdotb`, and `fvdott`; errors cover bad ZA suffixes, illegal `w8`-`w11` selector registers, invalid vector-select ranges, wrong vector grouping counts, restricted source register ranges, and lane index bounds. Dependencies/integration: `llvm-mc -mattr=+sme-f8f16,+sme-f8f32`. Risks/study notes: this file documents the complicated ZA slice syntax better than the positive file.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/dot.s`
Purpose: positive encoding/disassembly test for SME FP8 dot products into ZA. Important coverage includes `fdot` into `za.h` and `za.s`, vector-group sizes `vgx2`/`vgx4`, single-vector and vector-list sources, and indexed-lane forms plus `fvdot`/`fvdotb`/`fvdott` variants. Dependencies/integration: `llvm-mc`, `llvm-objdump`, `+sme-f8f16,+sme-f8f32`. Risks/study notes: the same encoding may pretty-print with implied `vgx2`/`vgx4`; that normalization is part of the test.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/faminmax-diagnoctics.s`
Purpose: negative diagnostics for SME2 list-based `famax`/`famin`. Important failures are wrong operand element widths and invalid vector-list ranges/alignment for 2-vector and 4-vector forms. Dependencies/integration: `llvm-mc -mattr=+sme2,+faminmax`. Risks/study notes: filename has a typo (`diagnoctics`), but content is standard negative coverage.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/faminmax.s`
Purpose: positive encoding/disassembly test for SME2 list-based `famax`/`famin`. Important coverage spans `.h`, `.s`, and `.d` list pairs and quads, with feature gating on `faminmax sme2`. Dependencies/integration: `llvm-mc`, `llvm-objdump`. Risks/study notes: compare 2-vector vs 4-vector encodings; list arity changes opcode fields.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/fscale-diagnostics.c`
Purpose: negative diagnostics for SME2 FP8 `fscale`, despite the misleading `.c` extension. Important failures include invalid single-vector vs list operands, mismatched element widths, and misaligned 2-vector/4-vector list ranges. Dependencies/integration: `llvm-mc -mattr=+sme2,+fp8`. Risks/study notes: content is assembly; extension should not be read as C semantics.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/fscale.s`
Purpose: positive encoding/disassembly test for SME2 FP8 `fscale` on 2-vector and 4-vector SVE list groups. Important forms cover `.h/.s/.d` lists combined with either a single vector element source or another list. Dependencies/integration: `llvm-mc`, `llvm-objdump`, `+sme2,+fp8`. Risks/study notes: like other SME2 list instructions, valid starting vector alignment is a core constraint.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/lut-diagnostics.s`
Purpose: negative diagnostics for SME2p1 `luti4` using `zt0`. Important failures are invalid destination vector-list shapes and invalid vector grouping counts for the source list. Dependencies/integration: `llvm-mc -mattr=+sme2p1,+sme-lutv2`. Risks/study notes: small but captures the special strided/grouped operand forms.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/lut.s`
Purpose: positive encoding/disassembly test for SME2p1 `luti4` using the `zt0` table register. Important coverage includes contiguous four-vector destinations and strided `{z0.b, z4.b, z8.b, z12.b}` style destinations. Dependencies/integration: `llvm-mc`, `llvm-objdump`, `+sme2p1,+sme-lutv2`. Risks/study notes: this is distinct from the non-SME vector LUT tests because the table source is `zt0`.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/mla-diagnostics.s`
Purpose: extensive negative diagnostics for SME FP8 matrix multiply-accumulate into ZA. Important mnemonics are `fmlal` and `fmlall`; error coverage includes malformed ZA slice ranges like `0:1`/`4:7`, illegal selector registers, bad source grouping counts, restricted vector source ranges, wrong ZA suffixes, and lane bounds `[0,15]`. Dependencies/integration: `llvm-mc -mattr=+sme-f8f16,+sme-f8f32`. Risks/study notes: this is the most detailed specification in the prompt for ZA slice syntax and should be read alongside `FP8_SME2/dot-diagnostics.s` for the shared operand model.
