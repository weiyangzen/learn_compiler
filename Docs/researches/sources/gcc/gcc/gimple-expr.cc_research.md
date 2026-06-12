# Research: sources/gcc/gcc/gimple-expr.cc

## Purpose
This file provides core utilities for reasoning about GIMPLE-compatible types, declarations, expressions, addresses, and temporaries. It defines much of the middle-end's notion of what is a legal GIMPLE value, lvalue, invariant, register-like object, condition expression, and useless type conversion.

## Important APIs/Data Structures
- Type compatibility:
  - `useless_type_conversion_p`
  - inline wrapper `types_compatible_p` declared in the header.
- Function-body accessors:
  - `gimple_set_body`
  - `gimple_body`
  - `gimple_has_body_p`
- Declaration/temp helpers:
  - `gimple_decl_printable_name`
  - `copy_var_decl`
  - `create_tmp_var_name`
  - `create_tmp_var_raw`
  - `create_tmp_var`
  - `create_tmp_reg`
  - `create_tmp_reg_fn`
- Expression classifiers and canonicalizers:
  - `extract_ops_from_tree`
  - `gimple_cond_get_ops_from_tree`
  - `canonicalize_cond_expr_cond`
  - `is_gimple_lvalue`, `is_gimple_val`, `is_gimple_reg`, `is_gimple_address`, `is_gimple_mem_ref_addr`, and related predicates.
- Addressability queue:
  - static `hash_set<tree> *mark_addressable_queue`
  - `mark_addressable`
  - `flush_mark_addressable_queue`

## Control Flow
The file is mostly library-style helpers rather than a single pass. The largest logic cluster is `useless_type_conversion_p`, which performs a structured case analysis over GCC type classes:
- pointer address spaces and function-pointer distinctions first,
- stripping top-level qualifiers,
- rejecting mode changes,
- then handling integral, floating, fixed-point, pointer, complex, vector, array, function/method, aggregate, and offset types with specific compatibility rules.

Temporary creation flows through `create_tmp_var_name` to build a unique identifier, `create_tmp_var_raw` to allocate a compiler-generated `VAR_DECL`, and optionally `gimple_add_tmp_var` or `gimple_add_tmp_var_fn` to register it with the current function.

Expression normalization helpers decompose trees into GIMPLE RHS operands, canonicalize boolean conditions into comparison form, and classify whether trees can legally appear in various GIMPLE contexts.

Addressability changes are deferred during RTL expansion: `mark_addressable` normalizes the referenced base object, `mark_addressable_1` either sets `TREE_ADDRESSABLE` immediately or queues it, and `flush_mark_addressable_queue` applies queued changes once GIMPLE concerns no longer matter.

## Dependencies
- Core tree/GIMPLE infrastructure: `tree.h`, `gimple.h`, `gimple-ssa.h`, `gimplify.h`.
- Type/layout helpers: `stor-layout.h`, `attribs.h`, `target.h`.
- EH/folding support: `tree-eh.h`, `fold-const.h`.
- Demangling: `demangle.h`.
- Container support: `hash-set.h`.
- Generated GTY support via `#include "gt-gimple-expr.h"` at the end.

## Integration Points
- These predicates and builders are used pervasively across gimplification, SSA construction, optimization passes, and diagnostics.
- `gimple_decl_printable_name` bridges compiler IR and user-facing naming by demangling C++ assembler names when available.
- Temporary-variable helpers integrate with current-function bookkeeping through `gimple_add_tmp_var*`.
- Deferred addressability interacts with the transition from GIMPLE to RTL to avoid invalidating earlier SSA assumptions mid-expansion.

## Risks
- `useless_type_conversion_p` effectively encodes middle-end type semantics; small rule changes can have broad optimizer impact.
- The file deliberately treats some language-level distinctions as irrelevant in the middle-end and preserves others; incorrect balance here can erase required conversions or inhibit optimization.
- Temporary creation asserts non-addressable complete types for `create_tmp_var`, so misuse tends to fail hard.
- Addressability queuing is stateful and tied to `currently_expanding_to_rtl`; ordering bugs could make variables unexpectedly memory-based or leave stale SSA assumptions.

## Test/Build Signals
- Because these helpers are reused widely, regressions tend to appear across many optimization and gimplification tests rather than in one narrow area.
- Strong test signals include condition canonicalization, legality predicates for GIMPLE operands, demangled-name formatting, temporary-variable creation, and conversions involving vectors, arrays, function types, and special integer kinds such as `BITINT_TYPE`.
- The final `gt-gimple-expr.h` include means build success also depends on correct GTY generation for static state such as `tmp_var_id_num`.
