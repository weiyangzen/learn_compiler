# Research: sources/gcc/gcc/lto/lang-specs.h

## Purpose
`lang-specs.h` adds the LTO frontend entry to GCC’s driver “compilers” table. It tells the driver how to invoke `lto1` when the pseudo-language `@lto` is selected.

## Important APIs/data structures
- The file contributes one struct-literal entry:
  `{"@lto", "lto1 %(cc1_options) %i %{!fsyntax-only:%(invoke_as)}", ...}`
- The fields encode:
  - language tag: `@lto`
  - command spec: run `lto1`, pass `%(cc1_options)`, the input `%i`, and unless `-fsyntax-only` was requested, also run the assembler spec `%(invoke_as)`
  - `combinable = 1`
  - `needs_preprocessing = 0`

## Control flow
There is no standalone control flow. GCC’s driver includes this fragment into its language/spec tables and later interprets the command-spec string when dispatching a compilation.

## Dependencies
- It depends on GCC driver machinery understanding spec-string placeholders like `%(cc1_options)`, `%i`, and `%{...}`.
- It assumes the `lto1` executable exists in the expected toolchain layout.

## Integration points
- This is the handoff from the generic driver layer into the LTO frontend binary.
- The `invoke_as` tail means the LTO frontend can participate in flows that still end in assembly/object generation rather than being a pure analysis pass.

## Risks
- Spec strings are compact but fragile. Small placeholder mistakes can change driver behavior globally.
- Because this is just a table fragment, build integration errors usually surface only when the driver actually tries to compile LTO input.

## Test/build signals
- The strongest signal is successful GCC driver invocation on LTO input, proving that `@lto` resolves to `lto1` correctly.
- `-fsyntax-only` behavior is encoded directly here, so tests that compare assembly invocation versus syntax-only operation exercise the intended branch.
