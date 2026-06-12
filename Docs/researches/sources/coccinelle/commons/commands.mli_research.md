# Research: sources/coccinelle/commons/commands.mli

## Purpose
This interface publishes the configured command names for OCaml toolchain executables used by the `commons` layer or consumers above it. It centralizes command selection behind typed values rather than scattering literal executable names across the codebase.

## Important APIs/Data Structures
- `val ocamlfind_cmd : string`
- `val ocamlc_cmd : string`
- `val ocamlopt_cmd : string`
- `val ocamldep_cmd : string`

## Control Flow
1. Other modules read these string values when they need to invoke OCaml build tools.
2. The implementation side can decide whether the values are defaults, configured paths, or environment-dependent selections.

## Dependencies
- Interface has no explicit module dependencies beyond the standard `string` type.
- Operationally depends on a matching implementation and on those external commands existing in the runtime environment.

## Integration Points
- Provides a single place for tool invocation configuration that can be shared by build helpers, script generation, or dynamic compilation support.
- Particularly relevant in a project like Coccinelle that sometimes compiles or loads generated OCaml code.

## Risks
- The API exposes only raw strings, so callers must still handle quoting, path lookup, and execution failures themselves.
- Without the implementation file, it is unclear whether these values are configurable or fixed, which can matter for portability.

## Test/Build Signals
- Interface compilation ensures the implementation must provide all four tool-command selectors.
- Their existence is a signal that some parts of the system dynamically invoke the OCaml toolchain rather than relying only on static build rules.
