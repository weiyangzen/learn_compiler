# Research: sources/gcc/gcc/testsuite/gcc.target/h8300/add-3.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/h8300/add-3.c` is a small harness around `add.c`. Its job is to compile or run the shared implementation under h8300-specific options such as "-msx -mint32 -O2", keeping the semantic check separate from the code-generation template.

## Important APIs/Data Structures
- Local test companions included directly: `"add.c"`.

## Control Flow
The file's own flow is intentionally thin: it includes `add.c` and either forwards control into the companion's `main`/helpers or contributes just enough harness code to execute the shared logic. The real sequence of operations therefore lives in the included sibling, while this wrapper controls the mode (`run` vs `compile`).

## Dependencies
Included headers or sibling sources: `"add.c"`. Direct `dg-options`: `"-msx -mint32 -O2"`.

## Integration Points
The main integration point is the H8/300 backend, especially combine opportunities, condition-code reuse, and inline-asm interactions. The wrapper also integrates with a sibling `.c` file that holds the shared implementation under test. `dg-final` assembly scans make the emitted textual assembly part of the observable interface.

## Risks
Wrapper files can hide drift if the included companion changes semantics while this harness remains trivially green. Negative assembly scans are sensitive to harmless mnemonic aliases, peepholes, or pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-msx -mint32 -O2"`.
- `dg-final` and scan summary: 1 parsed final directive(s), 0 raw assembler scan(s), 0 counted scan(s), 1 negative scan(s), 0 warning marker(s), and 0 error marker(s).
