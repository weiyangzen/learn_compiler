# Research: sources/gcc/gcc/go/lang-specs.h

## Purpose
`lang-specs.h` contributes Go entries to GCC’s `default_compilers` table. It tells the driver how `.go` files map to the internal `@go` language and how `@go` invocations dispatch to the `go1` frontend plus assembler phase.

## Important APIs/data structures
- The file is just two `default_compilers` table entries:
  one for `".go" -> "@go"`,
  and one for `"@go" -> "go1 %i %(cc1_options) %{I*} %{L*} %D %{!fsyntax-only:%(invoke_as)}"`.
- The spec string is the key data structure; it relies on GCC’s driver spec language to splice options and conditional assembler invocation.

## Control flow
- When GCC sees a `.go` input, this table maps it to the internal `@go` language.
- The `@go` rule then runs `go1` with the current input, normal cc1 options, include/library options, and dependency output options.
- Unless `-fsyntax-only` is in effect, the spec also invokes the assembler via `%(invoke_as)`.

## Dependencies
- This header is consumed by GCC driver code, not by the Go frontend directly.
- It assumes the presence of the `go1` frontend executable and standard spec variables such as `%(cc1_options)` and `%(invoke_as)`.

## Integration points
- `gospec.cc` augments the higher-level driver policy around these base specs.
- The overall Go driver pipeline depends on this mapping being present in GCC’s `default_compilers` array.

## Risks
- The file is small, but any spec-string breakage would make `.go` handling fail at the driver level before frontend semantics are reached.
- It hardcodes `go1`, so naming or invocation-contract changes in the frontend binary must be reflected here.

## Test/build signals
- Successful `gcc foo.go` dispatch into `go1` is the direct signal.
- `-fsyntax-only` behavior is an explicit control-flow branch in the spec and should suppress assembler invocation.
- Because the file is declarative, integration with the GCC driver build is the meaningful validation path.
