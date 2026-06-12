# Research: sources/gcc/gcc/testsuite/jit.dg/test-calling-function-ptr.c

## Purpose
This runtime testcase verifies creation and use of function-pointer types in libgccjit, including indirect calls through a function pointer parameter.

## Important APIs/Data Structures
- Builds function pointer type `void (*)(int, int, int)` using `gcc_jit_context_new_function_ptr_type`.
- Checks the debug string for that type to ensure readable/intended rendering.
- Generated exported function `test_calling_function_ptr(fn_ptr, a)` calls `fn_ptr(a*3, a*4, a*5)`.
- Native helper `function_called_through_fn_ptr` records received arguments in `called_through_ptr_with`.

## Control Flow
- `create_code` constructs the function-pointer type, emits the generated caller, and lowers the indirect call with `gcc_jit_context_new_call_through_ptr`.
- `verify_code` resolves the generated function, passes the native recorder callback and value `5`, then checks the recorded arguments.

## Dependencies
- Depends on libgccjit function-pointer APIs and `harness.h`.
- Uses the host C callback as the indirect-call target.

## Integration Points
- Validates a core FFI feature distinct from named imported functions.
- The debug-string assertion also checks reflection/reporting quality for function-pointer types.

## Risks
- Indirect calls stress ABI lowering and type identity more than direct imported calls.
- Debug-string exactness can make the test sensitive to formatting-only changes.

## Test/Build Signals
- Runtime pass means the callback receives `15`, `20`, and `25`.
- The initial debug-string check is an additional API-level signal before compilation completes.
