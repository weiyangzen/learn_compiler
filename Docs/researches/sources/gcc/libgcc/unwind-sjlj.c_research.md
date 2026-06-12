# Research: sources/gcc/libgcc/unwind-sjlj.c

## Purpose
This file implements the setjmp/longjmp-based unwinder used on targets configured for SJLJ exceptions. Instead of decoding DWARF metadata, it walks a chain of registered function contexts created by compiler-emitted support code.

## Important APIs/Data Structures
- `struct SjLj_Function_Context` is the central runtime record: linked-list link, call-site index, EH data words, personality pointer, LSDA pointer, and saved jump buffer.
- `struct _Unwind_Context` simply wraps the current `SjLj_Function_Context *`.
- Registration APIs: `_Unwind_SjLj_Register` and `_Unwind_SjLj_Unregister`.
- Local helpers manage thread-local or static current-context state via `fc_key_init_once`, `_Unwind_SjLj_GetContext`, and `_Unwind_SjLj_SetContext`.
- The generic unwind entry points are instantiated by including `unwind.inc` with SJLJ-specific helper macros/functions.

## Control Flow
- Each protected function registers its context on entry and unregisters on exit.
- Unwinding walks the linked context chain rather than stack frame metadata.
- `_Unwind_GetIP` returns `call_site + 1`, matching the SJLJ personality convention used in `unwind-c.c`.
- `uw_frame_state_for` exposes only the personality pointer; `uw_update_context` and `uw_advance_context` move to the previous registered context.
- `uw_install_context` restores the selected context by updating the current-context pointer and long-jumping into the saved environment.

## Dependencies
- Uses `gthr.h` for thread-local context support when available.
- Depends on setjmp/longjmp facilities or the compiler builtins selected by `__LIBGCC_DONT_USE_BUILTIN_SETJMP__`.

## Integration Points
- Shares the common state machine from `unwind.inc`.
- Interacts with `unwind-c.c`, whose SJLJ personality interprets call-site indexes instead of raw instruction addresses.

## Risks
- Correctness depends on compiler-generated `SjLj_Function_Context` layout matching the runtime definition exactly.
- The CFA model is approximate; comments explicitly note that `_Unwind_GetCFA` is only a crude imitation under SJLJ.
- Thread-local context fallback to a static chain is less safe in non-threaded or partially threaded configurations.

## Test/Build Signals
- Relevant only with `__USING_SJLJ_EXCEPTIONS__`.
- Good validation signals are nested throw/catch, cleanup, resume, and multithreaded exception tests on SJLJ targets.
