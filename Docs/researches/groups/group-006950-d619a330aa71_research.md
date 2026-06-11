## `sources/llvm-project/llvm/test/MC/WebAssembly/basic-assembly.s`
Purpose: broad WebAssembly MC smoke test that round-trips textual assembly and separately verifies object emission under `+tail-call,+reference-types,+atomics,+simd128,+nontrapping-fptoint`. Key symbols are `something1/2/3`, `__stack_pointer`, `__cpp_exception`, `.L.str`, and the empty `externref`/`funcref`/`exnref` tables; it exercises function/global/tag/table directives, locals, immediates, control flow, indirect/tail calls, SIMD, atomics, relocatable data references, data/init-array sections, and printer normalization via `llvm-mc` + `FileCheck`. Risk: golden text is intentionally wide and brittle to printer spelling/default-table-name changes. Study note: this is the best single specimen here for mapping Wasm pseudo-ops to printed assembly and section layout.

## `sources/llvm-project/llvm/test/MC/WebAssembly/block-assembly.s`
Purpose: checks typed block/loop/if/try syntax plus branch typing when `+exception-handling` is enabled. Important symbols are `__cpp_exception` and `block_branch_test`; dependencies are `llvm-mc` text printing, object emission, and `FileCheck` expectations for label comments, typed block signatures, and polymorphic-stack behavior after `br`. Risk: comments and label numbering are printer-sensitive. Study note: useful for understanding block parameter/result notation such as `(i32, i64) -> (i32, f32)` and how branch targets consume/produce values.

## `sources/llvm-project/llvm/test/MC/WebAssembly/bulk-memory-encodings.s`
Purpose: encoding test for bulk-memory opcodes on both `wasm32` and `wasm64`. Key configuration is `split-file` into `wasm32.s`/`wasm64.s` plus `-mattr=+bulk-memory`; it verifies `memory.init`, `data.drop`, `memory.copy`, and `memory.fill` byte encodings while varying address operand widths between 32-bit and 64-bit. Risk: only encodings are checked, not object-level relocations or semantic typing. Study note: the immediate pairs show memory/data segment indices explicitly.

## `sources/llvm-project/llvm/test/MC/WebAssembly/call-indirect-relocs.s`
Purpose: verifies that `call_indirect` with an explicit table under `+reference-types` emits both type-index and table-number relocations. Important symbols are `test0` and `empty_fref_table`; `obj2yaml` checks the TYPE, TABLE, CODE relocation entries, and linking symbol table. Risk: relocation offsets and raw body bytes are exact and can shift with assembler encoding changes. Study note: compare the textual `call_indirect empty_fref_table, (i32, f64) -> ()` with `R_WASM_TYPE_INDEX_LEB` plus `R_WASM_TABLE_NUMBER_LEB`.

## `sources/llvm-project/llvm/test/MC/WebAssembly/comdat-sections.s`
Purpose: tests Wasm comdat grouping for functions and custom sections. Important items are `.section ...,"G",@,name,comdat`, functions `foo`/`bar`, and duplicate `.debug_foo` custom sections; `obj2yaml` validates separate custom sections plus distinct `linking` comdat groups, including the assembler-created function section for `bar`. Risk: relies on section index ordering in the linking metadata. Study note: shows that identically named custom sections can coexist when attached to different comdats.

## `sources/llvm-project/llvm/test/MC/WebAssembly/common-error.s`
Purpose: negative test proving `.comm` is rejected for Wasm. It depends on `not llvm-mc` and exact diagnostic text for `x` and `y`; integration role is guarding unsupported common-symbol handling in the assembler. Risk: line numbers and wording are fragile by design. Study note: this documents a backend limitation, not a parse ambiguity.

## `sources/llvm-project/llvm/test/MC/WebAssembly/data-section-combined.s`
Purpose: verifies multiple data symbols can share one custom data section and still produce correct code/data relocations. Important symbols are `test0`, `a`, `b`, and section `mysec`; the second RUN uses `llvm-objdump -d -t -r` to confirm `i32.const` immediates relocate to offsets `0` and `8` with `R_WASM_MEMORY_ADDR_SLEB`. Risk: relocation offsets are layout-sensitive. Study note: good example of how `.size` boundaries define symbol addresses within one segment.

## `sources/llvm-project/llvm/test/MC/WebAssembly/data-section.s`
Purpose: minimal regression for a relocatable data symbol referenced from code on both `wasm32` and `wasm64`. Key symbols are `test0`, `.L.str`, and `.Ltestlabel`; `obj2yaml` checks imported memory flags, `DATACOUNT`, code relocation kind `R_WASM_MEMORY_ADDR_SLEB`, data segment opcode (`I32_CONST` vs `I64_CONST`), and data symbol entries in the linking section. Risk: section/body bytes and relocation offsets are precise. Study note: this is the small canonical pattern for a single local data segment plus a code relocation.

## `sources/llvm-project/llvm/test/MC/WebAssembly/debuginfo-relocs.s`
Purpose: verifies metadata-section relocations pick Wasm-specific relocation types based on symbol kind. Important symbols are defined `bar`, undefined `undef`, and local data `.Ld`; `.debug_info` checks emit `R_WASM_FUNCTION_OFFSET_I32` for functions and `R_WASM_SECTION_OFFSET_I32` for data/section references. Risk: section/symbol indices must stay stable. Study note: this captures the distinction between debug custom sections and regular data/code relocation rules.

## `sources/llvm-project/llvm/test/MC/WebAssembly/eh-assembly.s`
Purpose: extensive exception-handling syntax/printer test for both new `try_table` forms and legacy `try`/`catch` forms under `+exception-handling`. Key symbols are tags `__cpp_exception`, `__c_longjmp`, helper `foo`, and functions `eh_test`/`eh_legacy_test`; coverage includes `catch_ref`, `catch_all_ref`, `throw_ref`, `rethrow`, typed multi-value try blocks, catch-less try forms, and loop-targeted catches. Risk: text expectations are wide and coupled to printer formatting. Study note: this file is the best localized reference for Wasm EH surface syntax supported by LLVM MC.

## `sources/llvm-project/llvm/test/MC/WebAssembly/export-name-invalid.s`
Purpose: parser-diagnostic coverage for malformed `.export_name` directives. It checks bad identifier tokens, missing commas/strings, trailing commas, and unterminated strings via exact line/column diagnostics from `not llvm-mc`. Risk: purely diagnostic; wording and column positions are intentionally pinned. Study note: valid syntax requires `.export_name <symbol>, <string-or-identifier>`.

## `sources/llvm-project/llvm/test/MC/WebAssembly/export-name.s`
Purpose: verifies `.export_name` printing and object export/linking metadata. Important symbols are `foo`, `square`, `mid$dollar`, and `mid?question`; `obj2yaml` checks the EXPORT section names and that the linking symbol table marks each function `EXPORTED`. Risk: export ordering is significant. Study note: the assembly printer normalizes the export target to a quoted string even when the source uses an identifier.

## `sources/llvm-project/llvm/test/MC/WebAssembly/externref.s`
Purpose: object-level test for `externref` globals and function signatures. Important symbols are mutable global `my_global` plus `read_externref`, `write_externref`, and `call_with_ref`; the YAML check verifies a GLOBAL section entry with `EXTERNREF`, `Mutable: true`, and `REF_NULL EXTERNREF` initialization. Risk: narrow coverage, but it pins default init semantics for ref globals. Study note: storing a reference global only needs `.globaltype ... externref`; no explicit initializer appears in source.

## `sources/llvm-project/llvm/test/MC/WebAssembly/func-attr.s`
Purpose: validates function-index relocations inside a custom metadata section. Key symbols are function `foo` and custom section `.custom_section.llvm.func_attr.custom0`; `foo@FUNCINDEX` must print unchanged and become `R_WASM_FUNCTION_INDEX_I32` in the custom section payload. Risk: depends on custom-section naming normalization (`llvm.func_attr.custom0`). Study note: this is a compact example of non-code metadata pointing at functions by index rather than address.

## `sources/llvm-project/llvm/test/MC/WebAssembly/func-end-errors.s`
Purpose: ensures Wasm functions must be explicitly terminated with `end_function` and that unmatched synthetic function blocks diagnose at EOF/function boundary. Important symbols are `test0/1/2`; the test uses absence/misplacement of `end_function` to force `Unmatched block construct(s) at function end: function`. Risk: line numbers are deliberate and brittle. Study note: unlike many other assembly syntaxes, Wasm MC uses `end_function` as a structural delimiter, not just an instruction alias.

## `sources/llvm-project/llvm/test/MC/WebAssembly/funcref-from-table.s`
Purpose: verifies a function can return `funcref` obtained from a table. Key symbols are global table `__indirect_function_table` and function `obtain_funcref_from_table_index`; `obj2yaml` checks the type signature `I32 -> FUNCREF`. Risk: minimal coverage, no explicit relocation check. Study note: this is the direct table-typed counterpart to `externref` examples elsewhere.

## `sources/llvm-project/llvm/test/MC/WebAssembly/function-references.s`
Purpose: encoding/fixup test for function-reference and call-ref instructions under `+reference-types,+tail-call,+gc`, plus a negative gate when `tail-call` is absent. Important symbols are `call_ref_void`, `call_ref_sig`, and `return_call_ref_void`; it checks `ref.cast`, `call_ref`, and `return_call_ref` encodings plus `@TYPEINDEX` fixups. Risk: the parser currently does not enforce all feature predicates, so the negative coverage is intentionally limited to tail-call. Study note: this file shows that typed function refs are encoded through type-index fixups, not function symbols.

## `sources/llvm-project/llvm/test/MC/WebAssembly/function-size-warning.s`
Purpose: compatibility test that legacy `.size` on function symbols is accepted but ignored with a warning. Important symbol is `foo`; the only semantic assertion is the diagnostic `warning: .size directive ignored for function symbols`. Risk: warning wording is pinned. Study note: it documents a migration behavior rather than emitted object structure.

## `sources/llvm-project/llvm/test/MC/WebAssembly/functype-invalid.s`
Purpose: parser-diagnostic coverage for malformed `.functype` directives. It exercises missing names/parens/arrows, unknown value type `i42`, malformed parameter lists, and trailing garbage after a complete signature. Risk: line/column positions are exact and sensitive. Study note: this is the compact grammar reference for `.functype` parsing failures.

## `sources/llvm-project/llvm/test/MC/WebAssembly/globals.s`
Purpose: creates and accesses real Wasm globals with multiple scalar types. Important symbols are `foo_global`, `global2`, `global3`, `global4`, and functions `read_global`/`write_global`; YAML checks pin mutability/default init expressions and linking symbol-table entries for each global. Risk: the source intentionally writes `global2` even though it is declared `immutable`, so the file is testing assembly/object formation rather than semantic rejection here. Study note: default zero initializers vary by type and mutability is carried in the GLOBAL section, not the symbol table.

## `sources/llvm-project/llvm/test/MC/WebAssembly/globaltype-invalid.s`
Purpose: negative coverage for `.globaltype` grammar and modifier validation. It checks missing symbol/type/modifier tokens, bad commas, unknown type `i42`, and unknown modifier `unmutable`. Risk: exact diagnostic text/columns are part of the test contract. Study note: only `immutable` is recognized as a modifier here.

## `sources/llvm-project/llvm/test/MC/WebAssembly/import-module-invalid.s`
Purpose: parser-diagnostic test for malformed `.import_module`. It covers non-identifiers, missing comma/field, trailing comma, and unterminated strings using `not llvm-mc`. Risk: output is entirely diagnostic-sensitive. Study note: syntax mirrors `.export_name`/`.import_name` patterns.

## `sources/llvm-project/llvm/test/MC/WebAssembly/import-module.s`
Purpose: verifies import module/name directives, default import behavior, UTF-8/special-character handling, and linking flags. Important symbols are imported functypes `foo`, `plain`, `utf8_import`, `mid$dollar`, `mid?question`, and local caller `test`; object checks cover explicit module/field pairs, default `env/plain`, and `EXPLICIT_NAME` flags in the linking symbol table. Risk: import order and quoting normalization are pinned. Study note: explicit module/name metadata affects linking flags even when the import symbol itself is undefined.

## `sources/llvm-project/llvm/test/MC/WebAssembly/import-name-invalid.s`
Purpose: negative parser coverage for malformed `.import_name` directives. It mirrors the `.import_module` error matrix: bad identifier, missing comma/value, trailing comma, and unterminated string. Risk: exact diagnostics are the payload. Study note: this keeps import field parsing behavior locked independently of module parsing.

## `sources/llvm-project/llvm/test/MC/WebAssembly/init-array-label.s`
Purpose: object-layout test for `.init_array` data labels and synthesized init-function metadata. Important symbols are `init1`, `init2`, data labels `p_init1`/`p_init2`, and section `.init_array.42`; YAML checks show one merged data segment, DATA symbols with offsets/sizes inside that segment, and `InitFunctions` entries with priorities `42` and default `65535`. Risk: symbol and segment offsets are layout-coupled. Study note: plain `.init_array` entries become both data contents and separate `InitFunctions` records.

## `sources/llvm-project/llvm/test/MC/WebAssembly/init-array.s`
Purpose: minimal `.init_array` test without labeled data symbols. Important symbols are `init1` and `init2`; `obj2yaml` checks only function symbols and `InitFunctions` ordering/default priority. Risk: narrow golden coverage means behavior outside linker metadata is untested here. Study note: unlike the labeled variant, there is no DATA section assertion because only init-function metadata matters.

## `sources/llvm-project/llvm/test/MC/WebAssembly/lit.local.cfg`
Purpose: local lit gating for this directory. It depends on `config.root.targets` and marks the suite unsupported when `"WebAssembly"` is absent, integrating these tests with LLVM’s target-enabled test selection. Risk: tiny but global for the directory. Study note: this explains why the WebAssembly MC tests are skipped on builds without the backend.

## `sources/llvm-project/llvm/test/MC/WebAssembly/lto-set-conditional.s`
Purpose: parser smoke test for `.lto_set_conditional`. Important symbols are alias pair `a`/`a.new`; the file intentionally has no `FileCheck` because success means “does not crash while parsing”. Risk: weak semantic coverage, strong regression value for parser stability. Study note: `.type a.new,@function` and a real body exist only to keep the symbol graph minimally well-formed.

## `sources/llvm-project/llvm/test/MC/WebAssembly/missing-features.s`
Purpose: verifies missing-feature diagnostics mention the required feature name. Important symbol is `needs_simd`; `i32x4.splat` inside a `v128`-returning function must fail with `instruction requires: simd128`. Risk: depends on exact wording of feature reporting. Study note: this is a feature-gate test, not a typing test.

## `sources/llvm-project/llvm/test/MC/WebAssembly/null-output.s`
Purpose: ensures object emission succeeds when the output path is `/dev/null`. Important symbol is `main`; the source uses standard `.text`, `.section .text.main`, `.type`, `.functype`, local body, and legacy `.size` label math. Risk: success-only test with no structural assertions. Study note: this guards command-path handling rather than backend semantics.

## `sources/llvm-project/llvm/test/MC/WebAssembly/objdump.s`
Purpose: checks `llvm-objdump -d` pretty-printing of Wasm locals and instructions. Important symbols are `test0` and `test1`; the file verifies local declarations (`f32, f64, v128, v128` and `i32, i64, funcref`) appear in disassembly ahead of byte offsets/opcodes. Risk: disassembler formatting and section offsets must remain stable. Study note: useful when tracing how MC-local groups are rendered back by `llvm-objdump`.

## `sources/llvm-project/llvm/test/MC/WebAssembly/reference-types.s`
Purpose: printer/encoding coverage for basic reference-type instructions under `+reference-types,+gc`. Important symbols are the small functions `ref_is_null`, `ref_null_test`, `ref_test_test`, signature-carrying ref functions, `ref_select_test`, `ref_block_test`, and `ref_func_test`; coverage includes `ref.null_*`, `ref.is_null`, `ref.test`, typed signatures with `funcref`/`externref`/`exnref`, typed select shorthands, reference-typed blocks, and `ref.func` fixups. Risk: encoded bytes and fixup placeholders are exact. Study note: this file is the compact map of reference-type syntax accepted by the assembler.

## `sources/llvm-project/llvm/test/MC/WebAssembly/reloc-code.s`
Purpose: verifies code-section relocations for direct calls, indirect calls, and relocatable memory operands, with and without `+reference-types`. Important symbols are globals/data `a`, `b`, undefined functions `c`, `d`, and `f1`; `llvm-readobj -r --expand-relocs` checks `R_WASM_MEMORY_ADDR_LEB`, `R_WASM_TYPE_INDEX_LEB`, `R_WASM_FUNCTION_INDEX_LEB`, and, under reference-types, added `R_WASM_TABLE_NUMBER_LEB` relocations for `__indirect_function_table`. Risk: relocation offsets depend on exact instruction encoding lengths. Study note: this clearly shows the MVP vs reference-types difference in `call_indirect` lowering.

## `sources/llvm-project/llvm/test/MC/WebAssembly/reloc-directive.s`
Purpose: tests the explicit `.reloc` directive in both printed assembly and emitted reloc tables. Important symbols are function `get_addr_func` and data `function_index_data`; one relocation targets code (`R_WASM_MEMORY_ADDR_SLEB` at `get_addr_func+2`) and another targets data (`R_WASM_FUNCTION_INDEX_I32`). Risk: depends on hand-crafted instruction padding to land the relocation in a canonical 5-byte SLEB field. Study note: the four `nop`s are structural test scaffolding, not semantics.

## `sources/llvm-project/llvm/test/MC/WebAssembly/reloc-pic.s`
Purpose: PIC/GOT relocation test on `wasm32`, including `@GOT`, `@MBREL`, and `@TBREL`. Important symbols are imported `default_func`, undefined data `default_data`, globals `__memory_base`/`__table_base`, local `hidden_func`, local data `.L.hidden_data`, and under `REF-` an extra local table `mytable`; YAML checks imported GOT globals, code relocations `R_WASM_GLOBAL_INDEX_LEB`, `R_WASM_MEMORY_ADDR_REL_SLEB`, `R_WASM_TABLE_INDEX_REL_SLEB`, element/data segments, and linking symbols. Risk: very sensitive to symbol/section numbering and raw function bodies. Study note: this is the main object-level reference for how LLVM models Wasm PIC through imported globals rather than ELF-style GOT sections.

## `sources/llvm-project/llvm/test/MC/WebAssembly/reloc-pic64.s`
Purpose: wasm64 counterpart of the PIC/GOT test. Important configuration changes are 64-bit memory/table/global types (`__memory_base`, `__table_base`) and 64-bit relocations `R_WASM_MEMORY_ADDR_REL_SLEB64` / `R_WASM_TABLE_INDEX_REL_SLEB64`; the rest of the structure mirrors the 32-bit case. Risk: body bytes and relocation offsets are specific to 64-bit immediates. Study note: compare this directly with `reloc-pic.s` to see which pieces widen and which remain 32-bit imported GOT globals.

## `sources/llvm-project/llvm/test/MC/WebAssembly/section-flags-changed.s`
Purpose: negative test that reopening a section with different flags is rejected. Important symbol is `foo`; after defining `.foo` with `"S"`, the second `.section .foo,"",@` must error with the expected previous flags value. Risk: error text includes the computed flag mask `0x1`. Study note: this protects MC section-uniquing semantics rather than Wasm-specific codegen.

## `sources/llvm-project/llvm/test/MC/WebAssembly/section-symbol.s`
Purpose: regression test for referring to a section symbol from another section. Important sections are `.debug_abbrev` and `.debug_info`; `.int32 .debug_abbrev0` checks the current Wasm section-symbol naming convention that appends `0`. Risk: comment notes this is a known imperfect behavior and the suffix is effectively contractual for now. Study note: the test documents current section-symbol spelling rather than ideal syntax.

## `sources/llvm-project/llvm/test/MC/WebAssembly/simd-encodings.s`
Purpose: exhaustive opcode/encoding coverage for Wasm SIMD, relaxed SIMD, and FP16 instructions under `-no-type-check`. Important configuration is `+simd128,+relaxed-simd,+fp16`; the file enumerates loads/stores, splats, shuffles, comparisons, arithmetic, conversions, relaxed ops, and FP16 vector ops with expected bytes. Risk: enormous golden surface, so any opcode-table renumbering or printer spelling change will fan out widely. Study note: this is effectively a byte-level opcode catalog for LLVM’s Wasm SIMD assembler.

## `sources/llvm-project/llvm/test/MC/WebAssembly/tables.s`
Purpose: object/printer/encoding coverage for table declarations and table instructions under `+reference-types`. Important symbols are tables `foo`, `bar`, `table1`, `table2` and functions `copy_tables`, `table_get`, `table_set`, `table_grow`, `table_fill`; checks cover `.tabletype` minima/maxima, encodings for `table.size/copy/get/set/grow/fill`, `R_WASM_TABLE_NUMBER_LEB` relocations, and linking symbol table entries for tables. Risk: relocation offsets and table indices are pinned. Study note: this is the best local reference for table instruction syntax and table section metadata.

## `sources/llvm-project/llvm/test/MC/WebAssembly/tabletype-invalid.s`
Purpose: parser-diagnostic coverage for malformed `.tabletype` directives. It checks missing identifiers, bad type token `i42`, missing integer minima/maxima, and trailing commas. Risk: exact diagnostic locations are part of the test. Study note: the grammar here expects `<sym>, <reftype>[, min[, max]]`.

## `sources/llvm-project/llvm/test/MC/WebAssembly/tag-section-decoding.s`
Purpose: regression test for ULEB128 decoding of a tag signature index above 63. Important symbol is `my_exception`; sixty-four distinct signatures are forced ahead of `throw my_exception` so the TAG section must contain `TagTypes: [ 64 ]`. Risk: long boilerplate is intentional scaffolding and depends on signature deduplication not collapsing these dummy functypes. Study note: this is about section decoding, not throw semantics.

## `sources/llvm-project/llvm/test/MC/WebAssembly/tag-section.s`
Purpose: basic object-section coverage for Wasm tags under `+exception-handling`. Important symbols are `my_exception`, `test_throw0`, and `test_throw1`; YAML and `llvm-readobj -S` checks validate the TAG section, `R_WASM_TAG_INDEX_LEB` relocations in CODE, and a TAG symbol entry in the linking custom section. Risk: section offset/size values are exact. Study note: the tag’s signature type is separate from the throwing functions’ own function signatures.

## `sources/llvm-project/llvm/test/MC/WebAssembly/tagtype-invalid.s`
Purpose: negative parsing coverage for `.tagtype`. It verifies rejection of non-identifier symbol names, trailing `, i32`, and extra tokens like `pub`. Risk: because `.tagtype` grammar is small, the diagnostics are extremely specific. Study note: the accepted form here is bare `.tagtype <sym> <valtypes...>` without comma separators.

## `sources/llvm-project/llvm/test/MC/WebAssembly/tail-call-encodings.s`
Purpose: encoding/fixup test for tail-call instructions, with and without reference-types. Important symbols are `bar1`, `foo1`, and `foo2`; checks cover `return_call` symbol fixups and `return_call_indirect` type-index fixups, plus a reference-types-specific printed table name for indirect form. Risk: the same opcode is checked through two printing modes, so printer defaults matter. Study note: this is the minimal Wasm tail-call byte-level reference in the set.

## `sources/llvm-project/llvm/test/MC/WebAssembly/tls.s`
Purpose: wasm32 TLS relocation and section-flag test. Important symbols are global `__tls_base`, function `tls_store`, undefined TLS symbol `tls_undefined`, and data `tls1`/`tls2` in `"T"` sections; object checks pin `R_WASM_MEMORY_ADDR_TLS_SLEB`, `R_WASM_GLOBAL_INDEX_LEB`, TLS flags on DATA symbols/segments, and GOT-TLS access via `global.get tls_undefined@GOT@TLS`. Risk: symbol indices and relocation offsets are exact. Study note: TLS is represented through section flags plus symbol flags, not a separate TLS section type in the YAML shown here.

## `sources/llvm-project/llvm/test/MC/WebAssembly/tls64.s`
Purpose: wasm64 TLS counterpart of the prior test. Important changes are `__tls_base` as `i64`, `i64.const tls1@TLSREL`, and relocation kind `R_WASM_MEMORY_ADDR_TLS_SLEB64`; otherwise the structure mirrors the wasm32 case. Risk: 64-bit immediate width makes offsets/body bytes more fragile. Study note: compare directly with `tls.s` to see the only widened piece is the address arithmetic, not the stored payload type.

## `sources/llvm-project/llvm/test/MC/WebAssembly/type-checker-br.s`
Purpose: positive execution of branch typing scenarios with no expected diagnostics. Important symbols are `br_block` and `br_func`; the test relies on `llvm-mc` succeeding while branches move values across nested block/function signatures. Risk: success-only coverage can miss subtle printer/object regressions. Study note: this file complements the negative branch cases in `type-checker-errors.s`.

## `sources/llvm-project/llvm/test/MC/WebAssembly/type-checker-disabled.s`
Purpose: confirms `-no-type-check` suppresses typing errors. Important symbols are `correctly_typed` and deliberately `incorrectly_typed`; both should assemble despite the second returning `i32` without pushing one. Risk: only assembler acceptance is covered. Study note: this separates parser/encoder behavior from the optional static type-check pass.

## `sources/llvm-project/llvm/test/MC/WebAssembly/type-checker-emit-after-unreachable.s`
Purpose: regression test for preserving `else` emission after `return` made the branch unreachable. Important symbol is `foo`; `FileCheck` validates the printed `else` still appears between `return` and `end_if`. Risk: narrow printer regression test. Study note: it documents stack-polymorphic unreachable state should not suppress structural control tokens.

## `sources/llvm-project/llvm/test/MC/WebAssembly/type-checker-errors.s`
Purpose: comprehensive negative suite for the WebAssembly assembly type checker under `+exception-handling,+reference-types,+tail-call`. Important coverage spans locals, globals, tables, blocks/loops/ifs/try-catch/try_table, direct and indirect calls, ref ops, branches, multi-value signatures, typed select, and propagation of `any` after earlier errors; integration role is locking both diagnostic content and source locations. Risk: this is the most brittle file in the group because almost every message, stack-shape printout, and line number is asserted. Study note: treat it as the behavioral spec for LLVM MC’s Wasm type checker.

## `sources/llvm-project/llvm/test/MC/WebAssembly/type-checker-return.s`
Purpose: positive assembly of return-related cases showing unreachable code is stack-polymorphic. Important symbols are three functions using `return`, `return_call_indirect`, and `return_call`, plus `fn_void_to_void`; despite extra pushed values, the file expects no diagnostics from `llvm-mc`. Risk: success-only test means it mainly guards against over-eager checker failures. Study note: this pairs with the negative return tests in `type-checker-errors.s` to show accepted unreachable-state behavior.

## `sources/llvm-project/llvm/test/MC/WebAssembly/type-index.s`
Purpose: minimal test that `call_indirect` synthesizes the right extra function type and imports the default indirect-function table. Important symbol is `test0`; YAML checks the two TYPE entries, imported `__indirect_function_table`, code relocations for `R_WASM_TYPE_INDEX_LEB` and `R_WASM_TABLE_NUMBER_LEB`, and table symbol in linking metadata. Risk: depends on default table import conventions. Study note: this is the smallest object-level example of type-index creation caused by an indirect call signature distinct from the enclosing function.

## `sources/llvm-project/llvm/test/MC/WebAssembly/typechecking-else.s`
Purpose: success test for reference-typed `if/else` under object emission. Important symbols are table `objects` and function `handle_value`; the control flow selects between `ref.null_extern` and `table.get objects` while returning `externref`. Risk: no FileCheck means only assembly success is asserted. Study note: it specifically protects type propagation across the `else` arm for reference values.

## `sources/llvm-project/llvm/test/MC/WebAssembly/typed-select.s`
Purpose: encoding coverage for typed `select` across scalar and reference types, plus a multi-value select form. Important symbols are `select_i32/i64/f32/f64/funcref/externref/exnref/select_multi`; checks pin the `0x1c` encoding, vector length byte, and value-type codes. Risk: multi-value select is not common tool output, so this is mostly a round-trip stability test. Study note: the file makes clear that typed select carries an explicit result-type vector in the instruction stream.

## `sources/llvm-project/llvm/test/MC/WebAssembly/wasm64.s`
Purpose: wasm64-specific smoke/object test for 64-bit memories, globals, tables, relocations, and addressing. Important symbols are globals `myglob64`/`__stack_pointer`, table `externref_table`, function `test`, and data `.L.str`; coverage includes 64-bit base addresses for loads/stores, relocatable offsets in code and data, imported 64-bit globals, 64-bit table limits, and 64-bit relocation kinds in CODE/DATA. Risk: raw body bytes and relocation offsets are tightly pinned. Study note: this is the main reference for what actually changes in MC output when moving from `wasm32` to `wasm64`.

## `sources/llvm-project/llvm/test/MC/WebAssembly/weak-alias.s`
Purpose: object test for weak aliases to both functions and data, including direct calls, indirect calls through stored table indices, and symbol-table/linking metadata. Important symbols are `foo`, weak alias `foo_alias`, `bar`, weak alias `bar_alias`, and pointer data `direct_address`/`alias_address`; the `REF` variant additionally checks table-number relocations under `+reference-types`. Risk: many section/symbol indices and relocation offsets are fixed. Study note: this shows Wasm models aliases as separate linking symbols that point at the same function/data segment, not as duplicated bodies.

## `sources/llvm-project/llvm/test/MC/WebAssembly/weak.s`
Purpose: minimal weak-symbol test for one hidden weak function and one weak undefined data symbol. Important symbols are `weak_function` and `weak_external_data`; YAML checks the linking symbol table flags `BINDING_WEAK`, `VISIBILITY_HIDDEN`, and `UNDEFINED`. Risk: narrow but exact metadata check. Study note: unlike `weak-alias.s`, this test does not involve aliases or multiple symbols sharing one definition.

## `sources/llvm-project/llvm/test/MC/X86/2011-09-06-NoNewline.s`
Purpose: regression that `llvm-mc` handles a one-line x86 assembly file without a trailing newline. Important content is the single `movl %gs:8, %eax`; integration role is pure parser robustness. Risk: no encoding/output check, only success. Study note: the `PR10869` comment anchors the historical bug.

## `sources/llvm-project/llvm/test/MC/X86/3DNow.s`
Purpose: encoding coverage for legacy 3DNow! and related instructions plus `prefetch*` and `femms`. Important symbols are the instructions themselves; `llvm-mc --show-encoding` and `FileCheck` pin opcode bytes for register and memory forms in AT&T syntax. Risk: exact byte expectations make this sensitive to any encoder-table change. Study note: useful as a compact catalog of the unusual `0x0f 0x0f ... imm8` 3DNow! encoding pattern.

## `sources/llvm-project/llvm/test/MC/X86/AES-32.s`
Purpose: 32-bit x86 AES-NI encoding test across many addressing modes and register forms. Important instructions are `aesdec`, `aesdeclast`, `aesenc`, `aesenclast`, `aesimc`, and `aeskeygenassist`; coverage includes absolute disp32, base/index/scale addressing, memory vs register source forms, and immediate handling for `aeskeygenassist`. Risk: very large golden byte surface. Study note: this is a strong reference for 32-bit ModRM/SIB formation around AES instructions.

## `sources/llvm-project/llvm/test/MC/X86/AES-64.s`
Purpose: 64-bit counterpart of the AES-NI encoding test with REX implications. Important coverage is the same instruction family as the 32-bit file but now spans `%xmm15` vs low registers and 64-bit addressing forms, so the bytes validate REX prefixes and 64-bit ModRM/SIB encodings. Risk: similarly broad and byte-sensitive. Study note: comparing this against `AES-32.s` isolates where REX and 64-bit addressing alter encodings.

## `sources/llvm-project/llvm/test/MC/X86/AMX/amx-error.s`
Purpose: negative semantic checks for AMX register distinctness constraints. It verifies several AMX compute instructions reject repeated `tmm` operands with `error: all tmm registers must be distinct`. Risk: diagnostics are exact and instruction-specific. Study note: this is not a parser failure; it is operand-validation logic in the X86 MC layer.

## `sources/llvm-project/llvm/test/MC/X86/AMX/amx-fp8-att.s`
Purpose: AT&T-syntax encoding coverage for AMX FP8 instructions. Important instructions are `tdpbf8ps`, `tdpbhf8ps`, `tdphbf8ps`, and `tdphf8ps`; `--show-encoding` pins VEX bytes for two register triplets. Risk: small file but exact opcode-map coverage. Study note: it pairs directly with the Intel-syntax variant to show syntax changes do not alter bytes.

## `sources/llvm-project/llvm/test/MC/X86/AMX/amx-fp8-intel.s`
Purpose: Intel-syntax mirror of the AMX FP8 encoding test. Important instructions are the same FP8 matrix ops, but operand order is Intel-style while the bytes remain identical to the AT&T file. Risk: mostly parser/pretty-printer syntax coverage. Study note: helpful for verifying LLVM’s Intel-syntax operand reversal on ternary AMX ops.

## `sources/llvm-project/llvm/test/MC/X86/AMX/x86-64-amx-bf16-att.s`
Purpose: AT&T-syntax encoding coverage for `tdpbf16ps` on x86-64. Important content is repeated encodings for two operand triplets; the file’s role is narrow opcode verification. Risk: somewhat redundant within the AMX suite, but redundancy helps catch accidental syntax/encoder regressions. Study note: comments note SIB usage generally for AMX memory tests, though this file itself is register-only.

## `sources/llvm-project/llvm/test/MC/X86/AMX/x86-64-amx-bf16-intel.s`
Purpose: Intel-syntax mirror for `tdpbf16ps`. Important point is byte identity with AT&T syntax despite operand-order reversal. Risk: minimal breadth. Study note: use it mainly as parser-syntax parity coverage.

## `sources/llvm-project/llvm/test/MC/X86/AMX/x86-64-amx-complex-att.s`
Purpose: AT&T-syntax encoding test for complex AMX FP16 ops `tcmmimfp16ps` and `tcmmrlfp16ps`. Important coverage is two register triplets for each instruction with fixed bytes. Risk: tiny but valuable because these instructions are rare and easy to regress in tables. Study note: complements the error test that enforces distinct `tmm` operands.

## `sources/llvm-project/llvm/test/MC/X86/AMX/x86-64-amx-complex-intel.s`
Purpose: Intel-syntax mirror for AMX complex FP16 encodings. Important content is syntax-parity for `tcmmimfp16ps` and `tcmmrlfp16ps`. Risk: low breadth, high specificity. Study note: operand order is the only visible source difference from the AT&T form.

## `sources/llvm-project/llvm/test/MC/X86/AMX/x86-64-amx-error.s`
Purpose: negative addressing-mode validation for AMX tile load/store instructions. It checks RIP-relative forms of `tileloadd`, `tileloaddt1`, and `tilestored` are rejected with `invalid operand for instruction`. Risk: exact diagnostic text is pinned. Study note: this documents a concrete addressing restriction in AMX memory forms.

## `sources/llvm-project/llvm/test/MC/X86/AMX/x86-64-amx-fp16-att.s`
Purpose: AT&T-syntax encoding smoke test for `tdpfp16ps`. Important content is one ternary register form with expected bytes. Risk: minimal coverage. Study note: useful as the smallest AMX FP16 encoding reference.

## `sources/llvm-project/llvm/test/MC/X86/AMX/x86-64-amx-fp16-intel.s`
Purpose: Intel-syntax mirror of the `tdpfp16ps` smoke test. Important content is operand-order reversal with the same bytes. Risk: tiny scope. Study note: this file exists mainly to keep Intel syntax wired up for a newer AMX opcode.

## `sources/llvm-project/llvm/test/MC/X86/AMX/x86-64-amx-int8-att.s`
Purpose: extensive AT&T-syntax encoding coverage for AMX int8 dot-product instructions. Important instructions are `tdpbssd`, `tdpbsud`, `tdpbusd`, and `tdpbuud`, repeated across multiple operand triplets; the role is byte-level stability for the opcode map. Risk: repetitive but intentionally wide golden coverage. Study note: this suite is about register-form encoding only; memory AMX coverage lives in the tile files.

## `sources/llvm-project/llvm/test/MC/X86/AMX/x86-64-amx-int8-intel.s`
Purpose: Intel-syntax mirror of the AMX int8 encoding matrix. Important content is the same four instructions with Intel operand order and matching bytes. Risk: mostly syntax-parity coverage. Study note: useful when checking that Intel parser handling did not diverge from AT&T for repeated ternary AMX ops.

## `sources/llvm-project/llvm/test/MC/X86/AMX/x86-64-amx-movrs-att.s`
Purpose: AT&T-syntax encoding coverage for AMX `tileloaddrs`/`tileloaddrst1`, including EVEX-encoded high GPR forms. Important coverage spans large displacements, scaled indexed forms, base-less SIB, `r16`/`r17` extended registers, and explicit `{evex}` forcing. Risk: complex address encodings make this byte-sensitive and valuable. Study note: this is the best local example of LLVM’s new extended-register plus EVEX handling for AMX move-with-streaming forms.

## `sources/llvm-project/llvm/test/MC/X86/AMX/x86-64-amx-movrs-intel.s`
Purpose: Intel-syntax mirror for the AMX `tileloaddrs`/`tileloaddrst1` coverage. Important forms match the AT&T file but use Intel memory syntax and explicit `{evex}` cases. Risk: same encoder brittleness as the AT&T file, plus syntax parsing. Study note: compare the two files when diagnosing address-expression parsing differences rather than byte generation.

## `sources/llvm-project/llvm/test/MC/X86/AMX/x86-64-amx-tf32-att.s`
Purpose: AT&T-syntax encoding smoke test for `tmmultf32ps`. Important content is two register-triplet encodings with fixed bytes. Risk: narrow but targeted at a less common AMX opcode. Study note: it is the TF32 analogue of the BF16/FP16 register-form tests.

## `sources/llvm-project/llvm/test/MC/X86/AMX/x86-64-amx-tf32-intel.s`
Purpose: Intel-syntax mirror for `tmmultf32ps`. Important point is confirming identical bytes with Intel operand ordering. Risk: small surface. Study note: mostly syntax-parity coverage for the TF32 opcode.

## `sources/llvm-project/llvm/test/MC/X86/AMX/x86-64-amx-tile-att.s`
Purpose: large AT&T-syntax encoding suite for AMX tile control and memory instructions. Important instructions are `tilerelease`, `tilezero`, `ldtilecfg`, `sttilecfg`, `tileloadd`, `tileloaddt1`, and `tilestored`; coverage spans RIP-relative, base/index/scale, large displacements, base-less SIB, and repeated forms to stress VEX encodings. Risk: very broad byte-level golden surface, especially around address encoding. Study note: this is the central AMX tile-memory reference in the subset.

## `sources/llvm-project/llvm/test/MC/X86/AMX/x86-64-amx-tile-intel.s`
Purpose: Intel-syntax mirror of the large AMX tile-instruction suite. Important content matches the AT&T file while validating Intel memory expressions, operand order, and pretty-printing for all tile control/load/store instructions. Risk: same broad encoding sensitivity plus Intel parser dependence. Study note: together with the AT&T file, it provides near-complete syntax parity coverage for AMX tile ops.
