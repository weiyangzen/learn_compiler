# Research: sources/gcc/gcc/m2/mc-boot/Gkeyc.h

## Purpose

`Gkeyc.h` is the public interface for the bootstrap compiler's C/C++ name-management and emitted-definition tracking layer. It allows other modules to reserve generated identifiers, describe runtime/helper usage, and later request the necessary support declarations for emitted C/C++ code.

## Important APIs/data structures

- Feature-use markers
  - `keyc_useGccTree`, `keyc_useGccLocation`, `keyc_useUnistd`, `keyc_useThrow`, `keyc_useStorage`, `keyc_useFree`, `keyc_useMalloc`, `keyc_useProc`, `keyc_useTrue`, `keyc_useFalse`, `keyc_useNull`, `keyc_useMemcpy`, numeric-limit markers, `keyc_useException`, `keyc_useComplex`, `keyc_useM2RTS`, `keyc_useStrlen`, `keyc_useCtype`.
- Emission APIs
  - `keyc_genDefs(mcPretty_pretty p)` and `keyc_genConfigSystem(mcPretty_pretty p)`.
- Scope/name APIs
  - `keyc_enterScope`, `keyc_leaveScope`, `keyc_cname`, `keyc_cnamen`, `keyc_cp`.
- Shared input types
  - `mcPretty_pretty` for output emission, `decl_node` for scope identity, `nameKey_Name` for interned names, and `DynamicStrings_String` for mangled-name returns.

## Control flow

Typical caller flow inferred from the interface:

1. Enter a declaration/code-generation scope with `keyc_enterScope`.
2. Ask `keyc_cname` or `keyc_cnamen` for a safe C/C++ name when emitting or recording a symbol.
3. Mark any required runtime/header constructs with the appropriate `keyc_use*` call.
4. Leave the scope with `keyc_leaveScope`.
5. When generating the surrounding support section, call `keyc_genDefs` and optionally `keyc_genConfigSystem`.

`keyc_cp` is a mode switch that extends the reserved-word set for C++ output.

## Dependencies

- `GmcPretty.h`
- `GDynamicStrings.h`
- `Gdecl.h`
- `GnameKey.h`
- Standard generated support headers and `bool`.

These dependencies show the header sits between AST/symbol logic and output emission.

## Integration points

- Included by code-generation modules that need to avoid C or C++ keyword collisions.
- Included by backend emitters that print support includes and helper typedefs into generated code.
- The `decl_node` scope parameter ties the API to the declaration tree rather than a generic lexical scope type.

## Risks

- The large number of `keyc_use*` toggles makes omission easy; the API relies on callers remembering to mark every helper they use.
- `keyc_cname` returns `NULL` when no renaming is needed and a new string when renaming is required, so callers must treat the return as optional rather than unconditional.
- `keyc_cnamen` hides mangling decisions behind interned names, which is convenient but makes debugging name collisions less obvious than the string-returning API.

## Test/build signals

- Compile-time success validates the shared type graph among `mcPretty`, `decl`, and `nameKey`.
- Link-time success requires the companion implementation to export the complete marker and mangling surface.
- End-to-end generated-code builds are the real signal, because incorrect usage only appears when emitted C/C++ is compiled.
