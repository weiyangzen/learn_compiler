# Research: sources/gcc/fixincludes/tests/base/com_err.h

## Purpose
This fixture records the expected output of the `stdio_va_list_clients` fix. It verifies that a client header using `va_list`-style APIs is rewritten to use `__gnuc_va_list` when appropriate.

## Important APIs/Data Structures
- Guard macro under test: `STDIO_DUMMY_VA_LIST_CLIENTS_CHECK`.
- Example transformed declaration: `extern void mumble( __gnuc_va_list);`

## Control Flow
1. Under the check macro, the fixed declaration is emitted.
2. The transformation is direct; it substitutes the expected GCC-compatible variadic-list type.

## Dependencies
- Derived from `inclhack.def` rule `stdio_va_list_clients`.
- Depends on GCC’s internal `__gnuc_va_list` type naming convention.

## Integration Points
- Part of the regression corpus for stdio/varargs compatibility fixes.
- Connects to broader header-cleanup logic around `va_list` clients in legacy vendor headers.

## Risks
- Type substitution around `va_list` is ABI- and compiler-sensitive.
- The fixture alone does not show bypass conditions from the source rule, such as existing `<stdarg.h>` usage or protected definitions.

## Test/Build Signals
- `STDIO_DUMMY_VA_LIST_CLIENTS_CHECK` is the test hook.
- Use of `__gnuc_va_list` is the primary expected-output signal.
- Generated preamble confirms fixture provenance.
