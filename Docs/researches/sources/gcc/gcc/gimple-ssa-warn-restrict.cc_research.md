# Research: sources/gcc/gcc/gimple-ssa-warn-restrict.cc

## Purpose
This file implements GCC's `wrestrict` pass and its reusable overlap/bounds checker for built-in memory and string functions. It detects destination/source overlap that violates `restrict`-style assumptions, and it also validates that computed offsets stay within known object bounds before overlap reasoning proceeds.

## Important APIs/data structures
- `pass_wrestrict`: `gimple_opt_pass` subclass. It owns a `pointer_query m_ptr_qry` used to resolve object references, offsets, and ranges.
- `pass_data_wrestrict`: pass registration metadata naming the pass `"wrestrict"`.
- `builtin_memref`: per-operand model of a built-in memory reference. Key fields include:
  - `ptr`, `ref`, `base`
  - `basesize`, `refsize`, `refoff`
  - `offrange[2]`, `sizrange[2]`
  - `maxobjsize`
  - `strbounded_p`
  It also provides methods such as `set_base_and_offset`, `extend_offset_range`, and `offset_out_of_bounds`.
- `builtin_access`: composite model of a builtin call involving destination and source references. It chooses overlap-detection strategy and computes write offsets. Important behaviors include `generic_overlap`, `strcat_overlap`, `strcpy_overlap`, `overlap_size`, `overlap`, and `strict`.
- Exported reusable APIs:
  - `check_bounds_or_overlap(gimple *, ...)`
  - `check_bounds_or_overlap(pointer_query &, gimple *, ...)`
- Diagnostic helpers such as `maybe_diag_overlap` and `maybe_diag_access_bounds`
- Debug-only dump hooks:
  - `dump_builtin_memref`
  - `dump_builtin_access`
  - `debug(gimple *, const builtin_access &)`

## Control flow
`pass_wrestrict::execute(function *)` enables ranger-backed pointer/range analysis and, if context-rich diagnostics are enabled but dominators are missing, computes dominance info for better diagnostic context. It then iterates all basic blocks and sends call statements to `check_call`.

`check_call` is a built-in filter and dispatcher:
- skips calls whose `OPT_Wrestrict` warning was already suppressed
- requires a normal built-in declaration
- decodes argument positions (`dst_idx`, `src_idx`, `bnd_idx`) from `DECL_FUNCTION_CODE`
- distinguishes raw memory functions from string functions
- validates argument count and basic types
- defaults unbounded string functions to a size of one when needed
- invokes `check_bounds_or_overlap(m_ptr_qry, ...)`
- suppresses the specific warning returned so the same call is not diagnosed twice

`check_bounds_or_overlap(pointer_query &, ...)` is the shared analysis entry point. It:
1. creates `builtin_memref` objects for destination and source
2. builds a `builtin_access` descriptor, which may normalize the two references based on the builtin family
3. computes strictness for bounds checking from `warn_array_bounds` and string-function specifics
4. validates destination and source offsets using `maybe_diag_access_bounds`
5. exits early for non-overlap-relevant functions such as `memmove` or `memset`
6. handles the trivial identical-pointer case
7. runs `maybe_diag_overlap`, which delegates to the chosen overlap detector on `builtin_access`

`builtin_access` picks different overlap semantics by builtin:
- generic copying behavior for raw memory operations
- `strcpy`-family behavior where reads depend on source NUL termination
- `strcat`-family behavior where the destination write starts at the end of the existing string
- no-overlap mode for calls where overlap is semantically allowed or irrelevant

The top-level overload `check_bounds_or_overlap(gimple *, ...)` simply constructs a local `pointer_query` from the current function's range query and forwards to the richer overload.

## Dependencies
- pointer and range reasoning: `pointer-query.h`, `gimple-range.h`, `tree-object-size.h`
- SSA/CFG context: `ssa.h`, `tree-ssa.h`, `tree-cfg.h`, `tree-dfa.h`, `cfgloop.h`
- shared access diagnostics: `gimple-ssa-warn-access.h`
- pass infrastructure: `tree-pass.h`
- GIMPLE/call utilities: `gimple.h`, `gimple-iterator.h`, `calls.h`
- diagnostics: `diagnostic-core.h`, `diagnostic-context-rich-location.h`, `gimple-pretty-print.h`, `intl.h`
- folding/constant helpers: `fold-const.h`

## Integration points
- Registered with the pass manager by `make_pass_warn_restrict(gcc::context *)`.
- The pass gate is broader than its name: it runs when `warn_array_bounds`, `warn_restrict`, or `warn_stringop_overflow` is enabled, because the same analysis supports several warning families.
- `gimple-ssa-warn-access.cc` includes this header and can coordinate with its overlap/bounds logic; the two files form a warning-analysis cluster around memory operations.
- The exported `check_bounds_or_overlap` functions are reusable outside the pass class, allowing other diagnostics to query the same overlap/bounds logic for a specific GIMPLE call.

## Risks
- Overlap and bounds reasoning is highly semantic to each builtin family; adding or modifying built-ins requires careful updates to the argument decoding and overlap strategy selection.
- `builtin_memref` and `builtin_access` encode many subtle assumptions about offsets, subobjects, string lengths, and object sizes. Small changes can easily swing between false positives and false negatives.
- The pass suppresses warnings after a diagnosis; incorrect warning-code selection would hide later, more accurate diagnostics.
- Diagnostic context may depend on dominator availability; if CFG state is inconsistent, context-rich notes could degrade or become misleading.

## Test/build signals
- `pass_data_wrestrict` and `make_pass_warn_restrict` are the primary registration signals for build integration.
- The reusable exported `check_bounds_or_overlap` functions are a strong signal that this file supports both pass-driven and ad hoc call-site diagnostics.
- Debug dump functions provide a built-in observability path for inspecting computed references and overlap state during compiler debugging.
- There are no local tests; regression confidence must come from GCC tests that cover overlapping `strcpy`/`strcat`/`memcpy` patterns, offset OOB cases, and interactions with `-Wrestrict`, `-Warray-bounds`, and `-Wstringop-overflow`.
