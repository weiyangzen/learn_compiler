# Research: sources/gcc/gcc/testsuite/rust/debug/custom_link_section.rs

## Purpose
This debug info test uses a deliberately small Rust source file to exercise attribute gates and compiler configuration handling. It keeps the scenario narrow so gccrs and the DejaGnu harness can attribute success, failure, or emitted diagnostics to one frontend or runtime behavior.

## Important APIs/data structures
- Callable items or macros defined here: not_in_text, main.
- Crate or item attributes present in the file: feature, no_core.
- Feature gates enabled in this testcase: no_core.

## Control flow
- The compiler first parses crate attributes, item declarations, and any inline DejaGnu expectations before running the relevant frontend checks.
- For debug-oriented files, the body is only large enough to force DWARF or assembler metadata emission, and `dg-final` checks inspect the resulting assembly text.
- `dg-final` directives add a post-compilation verification stage, usually by scanning generated assembly or debug records.

## Dependencies
- Rust feature gates enabled here: no_core.
- Rust attributes shaping the compilation environment: feature, no_core.
- DejaGnu directives embedded in comments drive the harness contract: // { dg-do compile }, // { dg-options "-gdwarf-5 -dA -w" }, // { dg-final { scan-assembler ".universe" } } */.

## Integration points
- The file integrates into the GCC Rust testsuite as a `debug info test`, so its pass/fail result feeds DejaGnu rather than Cargo.
- Debug cases integrate with assembler-level post checks that confirm gccrs emits the expected DWARF attributes, linkage markers, or ABI metadata.
- Entry points or helper items exposed to the harness include not_in_text, main.

## Risks
- Small tests like this are brittle to diagnostic wording and span changes, so frontend improvements can require synchronized testcase updates even when semantics stay correct.
- Feature-gated or `no_core` scaffolding can age poorly if gccrs changes bootstrap assumptions or stabilizes previously gated behavior.
- Debug metadata checks can be sensitive to backend, assembler, and target differences, which is why some files also carry skip conditions.

## Test/build signals
- Harness mode signals: dg-do: compile.
- Compiler option signals: dg-options: -gdwarf-5 -dA -w.
- Post-build verification directives: dg-final: { scan-assembler ".universe.
