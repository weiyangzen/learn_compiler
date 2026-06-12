# Research: sources/gcc/gcc/config/nds32/nds32-isr.cc

## Purpose
This file implements NDS32 interrupt/exception/reset support in the GCC backend. It records ISR metadata from function attributes, validates conflicting attribute combinations, emits vector/jump-table assembly sections at file end, and provides helper predicates used during prologue/epilogue and handler selection logic.

## Important APIs/Data Structures
- `static struct nds32_isr_info nds32_isr_vectors[NDS32_N_ISR_VECTORS]`: central per-vector state table covering category, function name, save policy, nesting policy, security level, reset metadata, and vector-count information.
- Backward-compatibility parsers:
  - `nds32_interrupt_attribute_parse_string`
  - `nds32_exception_attribute_parse_string`
  - `nds32_reset_attribute_parse_string`
  These parse legacy string-valued attributes and populate `nds32_isr_vectors`.
- Assembly emitters:
  - `nds32_emit_section_head_template`
  - `nds32_emit_section_tail_template`
  - `nds32_emit_isr_jmptbl_section`
  - `nds32_emit_isr_vector_section`
  - `nds32_emit_isr_reset_content`
- Validation/setup hooks:
  - `nds32_check_isr_attrs_conflict(tree func_decl, tree func_attrs)`
  - `nds32_construct_isr_vectors_information(tree func_attrs, const char *func_name)`
  - `nds32_asm_file_start_for_isr()`
  - `nds32_asm_file_end_for_isr()`
- Query helpers:
  - `nds32_isr_function_p(tree func)`
  - `nds32_isr_function_critical_p(tree func)`

## Control Flow
- Compilation-unit setup begins with `nds32_asm_file_start_for_isr`, which clears the entire `nds32_isr_vectors` table to default values.
- During function processing, `nds32_check_isr_attrs_conflict` validates that a declaration does not mix mutually exclusive save policies, nesting policies, or ISR categories, and also rejects ISR attributes under the Linux ABI.
- `nds32_construct_isr_vectors_information` is the main metadata-construction path:
  - It first looks up the save/nesting/category attributes.
  - If no interrupt/exception/reset attribute is present, it returns immediately.
  - It resolves security level from `secure(...)` when present, otherwise from the global `nds32_isr_secure_level` option state.
  - If the interrupt/exception/reset attribute argument is a `STRING_CST`, it uses the legacy parser and exits early.
  - Otherwise it interprets modern attribute arguments as integer ID lists and fills the corresponding vector entries.
  - Reset handling is special-cased to vector 0 and additionally records total vector count, NMI function, and warm-start function.
- At assembly-file end, `nds32_asm_file_end_for_isr` checks whether any vector entry is active. If not, it emits nothing.
- If reset is present, `nds32_emit_isr_reset_content` writes the `.rodata` reference tables plus the reset, NMI, and warm-handler sections.
- For interrupt/exception vectors, the file emits one jump-table section and one vector section per active entry. Critical ISRs skip the jump-table emission because they do not use the normal two-level handler path.
- `nds32_isr_function_p` and `nds32_isr_function_critical_p` are lightweight attribute predicates. The latter also supports a legacy string search for `"critical"` in backward-compatible attribute syntax.

## Dependencies
- GCC declaration/attribute APIs: `DECL_ATTRIBUTES`, `lookup_attribute`, `TREE_VALUE`, `TREE_CHAIN`, `TREE_CODE`, `TREE_INT_CST_LOW`, `IDENTIFIER_POINTER`.
- Output and assembly machinery: `asm_out_file`, `fprintf`, and target-specific section/symbol naming conventions.
- Diagnostics: `error`.
- String/token parsing utilities from the C library: `strcpy`, `strstr`, `strtok`, `atoi`, `strlen`, `snprintf`.
- NDS32 target state such as `nds32_isr_vector_size`, `nds32_isr_secure_level`, `NDS32_N_ISR_VECTORS`, and ISR enum values.

## Integration Points
- This file is the attribute-to-assembly bridge for NDS32 ISR support.
- It integrates frontend function attributes with backend assembly emission by capturing declaration metadata early and flushing the derived vector tables at file end.
- The emitted section names and first-level handler symbol names are part of the target ABI/runtime contract; other NDS32 runtime pieces must provide the referenced reset and handler entry points.
- Query helpers such as `nds32_isr_function_p` and `nds32_isr_function_critical_p` are likely consumed by prologue/epilogue or handler-lowering code to alter normal function generation for ISR bodies.

## Risks
- Legacy parsers use fixed-size `char[100]` buffers plus `strcpy`/`strtok`; long attribute strings can overflow or parse ambiguously.
- The string parser logic uses substring matching such as `"nested"` vs `"not_nested"` and depends on ordering to disambiguate; future attribute spelling changes could break that assumption.
- Vector IDs are written directly into the global table after minimal checking. Incorrect attribute validation upstream could turn into out-of-range writes or wrong vector population here.
- The file stores global mutable ISR state across the whole compilation unit. Reentrancy is not the goal, but any missed initialization or duplicated construction pass would corrupt emission.
- Backward-compatibility paths and modern attribute paths coexist, which increases maintenance burden and leaves room for divergent semantics.

## Test/Build Signals
- The file contains explicit `error(...)` diagnostics for invalid IDs, missing legacy `id=` fields, incompatible attribute mixes, and Linux-ABI misuse.
- Default initialization in `nds32_asm_file_start_for_isr` gives deterministic zeroed state for build reproducibility.
- There are no local tests or generated assertions here; confidence depends on attribute parsing tests, assembly output comparison, and end-to-end ISR runtime validation in the broader GCC test suite.
