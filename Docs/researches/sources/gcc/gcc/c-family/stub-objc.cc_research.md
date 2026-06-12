# Research: sources/gcc/gcc/c-family/stub-objc.cc

## Purpose
This file provides no-op and placeholder implementations for Objective-C and Objective-C++ hooks that the C and C++ front ends may reference even when Objective-C support is not active. It keeps non-Objective-C builds linkable without pulling in the full Objective-C front end.

## Important APIs/Data Structures
- The file defines a large surface of stubbed Objective-C entry points, including:
  - type/class queries such as `objc_is_class_name`, `objc_is_id`, `objc_is_object_ptr`
  - semantic helpers such as `objc_common_type`, `objc_compare_types`, `objc_have_common_type`
  - declaration/implementation lifecycle hooks such as `objc_start_class_interface`, `objc_finish_interface`, `objc_start_method_definition`, `objc_finish_method_definition`
  - expression builders such as `objc_build_message_expr`, `objc_build_selector_expr`, `objc_build_throw_stmt`
  - property/exception/foreach helpers
  - formatting helpers such as `objc_string_ref_type_p` and `objc_check_format_arg`
- Return conventions are intentionally trivial:
  - many functions return `0`/`NULL`
  - boolean predicates usually return `false`
  - a few passthroughs preserve input, such as `objc_lookup_ivar` and `objc_rewrite_function_call`
  - `objc_is_public` returns `1`
  - `objc_start_method_definition` returns `true`

## Control Flow
- Runtime behavior is almost entirely degenerate:
  - semantic hooks either do nothing or return “feature absent”
  - builder functions return null trees
  - declaration/statement lifecycle hooks are empty
- The file exists to satisfy symbol references, not to perform Objective-C semantics.

## Dependencies
- `c-common.h` for `enum rid`
- `c-objc.h` for Objective-C-facing declarations and enums
- GCC tree/vector core headers

## Integration Points
- Linked into C/C++ front ends when Objective-C-specific routines are referenced but full Objective-C support is not in play.
- Allows shared C-family code to call Objective-C hooks unconditionally and rely on the stub behavior when appropriate.

## Risks
- The large stub surface can hide accidental Objective-C feature use in non-Objective-C builds by failing softly instead of loudly.
- Some default return values are permissive (`objc_start_method_definition`, `objc_is_public`), so callers must not mistake stub success for real semantic support.

## Test/Build Signals
- Primary signal is link-time completeness for non-Objective-C front-end builds.
- Functional verification is negative: C/C++ builds without Objective-C should compile and link, and Objective-C-specific behavior should remain inert when these stubs are used.
