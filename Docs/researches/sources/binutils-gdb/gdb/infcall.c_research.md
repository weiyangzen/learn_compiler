# Research: sources/binutils-gdb/gdb/infcall.c

Source group: `group-000320-815799b3f400`
Grouped report: `Docs/researches/groups/group-000320-815799b3f400_research.md`

## `sources/binutils-gdb/gdb/infcall.c`
- Purpose: full inferior-function-call engine, including argument coercion, dummy-frame setup, target ABI invocation, async waiting with timeout, return-value extraction, and cleanup/error policy.
- Important symbols/configuration: user settings `may_call_functions_p`, `coerce_float_to_double_p`, `unwind_on_signal_p`, `unwind_on_terminating_exception_p`, `unwind_on_timeout_p`, `direct_call_timeout`, `indirect_call_timeout`; core routines `find_function_addr`, `call_function_by_hand`, `call_function_by_hand_dummy`, `run_inferior_call`, and helper FSM `call_thread_fsm`.
- Dependencies: deeply integrated with breakpoints, dummy frames, regcache, infrun, thread FSMs, language-specific argument rules, stack temporaries, and target `gdbarch` call/return hooks.
- Integration role: this is the architecture-independent orchestration layer that delegates ABI details to `gdbarch_push_dummy_call`, `gdbarch_return_value`, hidden-parameter rules, and function-pointer conversion hooks such as the IA-64 `.opd` handling.
- The control model is careful: a call-specific thread FSM suppresses normal stop reporting on success, captures return values before dummy-frame pop, and coordinates prompt/async stdin state while the synchronous infcall runs.
- Argument handling is more than casting: it can allocate inferior memory, honor Ada/Fortran conventions, synthesize pass-by-reference temporaries, invoke copy constructors, and later invoke destructors for non-trivial objects.
- Failure handling distinguishes several cases: explicit target errors, inferior exit, stop in another thread, random signal, timeout-triggered interruption, `std::terminate`, and internal breakpoints hit inside the callee.
- Risks/study notes: this file is stateful and exception-heavy, with many global/UI side effects; the best reading order is settings -> `value_arg_coerce` -> `find_function_addr` -> `call_thread_fsm`/timer -> `call_function_by_hand_dummy`.
