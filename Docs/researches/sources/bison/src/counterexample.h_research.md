# Research: sources/bison/src/counterexample.h

- Purpose: Declares the counterexample subsystem that can explain conflicts with concrete derivation examples.
- Important APIs/data structures: `counterexample_init`, `counterexample_free`, and `counterexample_report_state`.
- Control flow: The subsystem is initialized before conflict reporting, then asked to print examples for one conflicting state at a time, and finally cleaned up.
- Dependencies: `state.h`.
- Integration points: Called from `conflicts.c` when the `Wcounterexamples` warning category is enabled.
- Risks: The interface is intentionally narrow and hides substantial global state, so callers must respect the init/free lifecycle.
- Test/build signals: Output is directed either to `stderr` for warnings or to report streams for generated reports, which makes it suitable for golden-output testing.
