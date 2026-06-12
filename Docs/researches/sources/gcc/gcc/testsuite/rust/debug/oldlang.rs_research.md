# Research: sources/gcc/gcc/testsuite/rust/debug/oldlang.rs

## Purpose
This debug info test uses `oldlang.rs` to lock down attribute gates and compiler configuration handling. The source comment highlights the intent directly: Strict DWARF < 5 uses DW_LANG_C = 0x0002.

## Important APIs/data structures
- Callable items or macros defined here: main.
- Crate or item attributes present in the file: feature, no_core.
- Feature gates enabled in this testcase: no_core.

## Control flow
- The compiler first parses crate attributes, item declarations, and any inline DejaGnu expectations before running the relevant frontend checks.
- For debug-oriented files, the body is only large enough to force DWARF or assembler metadata emission, and `dg-final` checks inspect the resulting assembly text.
- `dg-final` directives add a post-compilation verification stage, usually by scanning generated assembly or debug records.

## Dependencies
- Rust feature gates enabled here: no_core.
- Rust attributes shaping the compilation environment: feature, no_core.
- DejaGnu directives embedded in comments drive the harness contract: // { dg-do compile }, // { dg-options "-gstrict-dwarf -gdwarf-3 -dA" }, // { dg-final { scan-assembler "0x2\[ \t]\[^\n\r]* DW_AT_language" } } */.

## Integration points
- The file integrates into the GCC Rust testsuite as a `debug info test`, so its pass/fail result feeds DejaGnu rather than Cargo.
- Debug cases integrate with assembler-level post checks that confirm gccrs emits the expected DWARF attributes, linkage markers, or ABI metadata.
- Entry points or helper items exposed to the harness include main.

## Risks
- Small tests like this are brittle to diagnostic wording and span changes, so frontend improvements can require synchronized testcase updates even when semantics stay correct.
- Feature-gated or `no_core` scaffolding can age poorly if gccrs changes bootstrap assumptions or stabilizes previously gated behavior.
- Debug metadata checks can be sensitive to backend, assembler, and target differences, which is why some files also carry skip conditions.

## Test/build signals
- Harness mode signals: dg-do: compile.
- Compiler option signals: dg-options: -gstrict-dwarf -gdwarf-3 -dA.
- Post-build verification directives: dg-final: { scan-assembler "0x2\[ \t]\[^\n\r]* DW_AT_language.
