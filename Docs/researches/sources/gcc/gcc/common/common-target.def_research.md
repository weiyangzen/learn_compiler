# Research: sources/gcc/gcc/common/common-target.def

## Purpose
This file is the declarative definition of GCC's common target-hook vector. It specifies which hooks exist, their types, defaults, and documentation, and is consumed through macro expansion rather than normal C++ parsing alone.

## Important APIs/Data Structures
The key API surface is the hook set for `gcc_targetm_common`: `handle_option`, `option_init_struct`, `option_optimization_table`, `default_target_flags`, `except_unwind_info`, `supports_split_stack`, `get_valid_option_values`, `compute_multilib`, `unwind_tables_default`, `have_named_sections`, and `always_strip_dotdot`. `HOOK_VECTOR` and `DEFHOOK`/`DEFHOOKPOD` drive layout and initialization.

## Control Flow
There is no runtime flow. The file is processed by macro consumers that either build the `gcc_targetm_common` struct layout, define initializer expressions, or emit documentation from the same source of truth.

## Dependencies
It requires `target-hooks-macros.h` and assumes default implementations such as `default_target_handle_option`, `default_except_unwind_info`, `default_get_valid_option_values`, `default_compute_multilib`, and `empty_optimization_table` are available from the common hook layer.

## Integration Points
`common-target.h` includes this file to declare the struct fields, while the hook-definition headers consume it to build `TARGETM_COMMON_INITIALIZER`. Every target-specific `targetm_common` instance therefore inherits this contract.

## Risks
The biggest risk is contract drift: changing hook names, types, or ordering here affects all macro consumers simultaneously. Default hook selection is also central; an incorrect default here propagates to every target that does not override it.

## Test/Build Signals
The file is validated mostly by compile-time expansion across multiple consumers. Build failures in hook struct layout, missing default functions, or mismatched signatures are the primary signals.
