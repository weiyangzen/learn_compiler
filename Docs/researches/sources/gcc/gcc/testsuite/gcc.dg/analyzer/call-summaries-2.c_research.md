# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/call-summaries-2.c

## Purpose
This file is a GCC analyzer testsuite input focused on interprocedural call-summary generation and reuse across helper functions and side effects. It encodes the scenario through `returns_const`, `test_summarized_returns_const`, `test_summarized_returns_const_2`, `returns_param`, `test_summarized_returns_param`, `writes_const_to_ptr`, plus 69 more function(s). The expected signal is expressed through diagnostics such as `"TRUE"`; `"TRUE"`; `"TRUE"`; `"TRUE"`; `"TRUE"`.

## Important APIs/Data Structures
Defined functions: `returns_const`, `test_summarized_returns_const`, `test_summarized_returns_const_2`, `returns_param`, `test_summarized_returns_param`, `writes_const_to_ptr`, `test_summarized_writes_const_to_ptr`, `test_summarized_write_through_null`, `writes_param_to_ptr`, `test_summarized_writes_param_to_ptr`, `test_summarized_writes_param_to_ptr_unknown`, `writes_to_global`, and 63 more. Named data structures/types: `struct coord`, `struct rect`, `struct bits`, `struct iv2`, `struct iv4`, `typedef iv2_t`, `typedef iv4_t`. Notable called APIs/builtins: `external_fn`, `__analyzer_eval`, `__analyzer_dump_path`, `__analyzer_get_unknown_ptr`, `returns_str`, `returns_element_ptr`, `__builtin_unreachable`, `__builtin_alloca`, `__builtin_va_arg`, `__builtin_va_copy`, `__builtin_va_end`, `__builtin_va_start`, `const_fn_1`, `__builtin_memcpy`, `returns_ptr_to_first_field`. Analyzer-only hooks: `__analyzer_eval`, `__analyzer_dump_path`, `__analyzer_get_unknown_ptr`.

## Control Flow
The scenario is split across 75 defined functions, led by `returns_const`, `test_summarized_returns_const`, `test_summarized_returns_const_2`, `returns_param`, `test_summarized_returns_param`, `writes_const_to_ptr`, `test_summarized_writes_const_to_ptr`, `test_summarized_write_through_null`, plus 67 more helpers. Control flow uses 3 `if` constructs, 1 `switch` construct, 1 `for` construct to force distinct analyzer states. The file also asks the analyzer to expose internal path/state information, so control-flow shape matters to the expected diagnostics.

## Dependencies
Includes: `stdlib.h`, `analyzer-decls.h`. Quoted local/test headers are part of the file contract: `analyzer-decls.h`. Build behavior depends on explicit options: `"-fanalyzer-call-summaries --param analyzer-min-snodes-for-call-summary=0"`.

## Integration Points
Analyzer intrinsics in use: `__analyzer_eval`, `__analyzer_dump_path`, `__analyzer_get_unknown_ptr`. DejaGnu expectations are attached inline through `dg-warning`, `dg-message` directives. `analyzer-decls.h` supplies test-only analyzer hooks used to assert facts or dump internal state.

## Risks
Primary regression risk is loss of precision around uninitialized read, buffer over-read, path/debug output, which would show up as missing warnings, changed note paths, or new false positives.

## Test/Build Signals
dg-additional-options: `"-fanalyzer-call-summaries --param analyzer-min-snodes-for-call-summary=0"`. dg-warning: `"TRUE"`; `"TRUE"`; `"TRUE"`; `"TRUE"`; `"TRUE"`. dg-message: `"when 'returns_const' returns"`; `"path"`.
