# Research: sources/gcc/gcc/d/dmd/mangle.h

## Purpose
Declares name-mangling entry points for D symbols and expressions, including D mangling and target-specific C++ mangling for Itanium and MSVC ABIs.

## Important APIs/data structures
APIs include `toCppMangleItanium`, `cppTypeInfoMangleItanium`, `cppThunkMangleItanium`, `toCppMangleMSVC`, `cppTypeInfoMangleMSVC`, `mangleExact`, and four `mangleToBuffer` overloads for `Type`, `Expression`, `Dsymbol`, and `TemplateInstance`.

## Control flow
Semantic/codegen code resolves a symbol or type, selects the appropriate ABI-specific entry point, and appends the mangled spelling into an `OutBuffer` or receives a finalized string. `mangleExact` suggests a precise function-signature path used where overload identity must be preserved.

## Dependencies
Only forward declarations are needed here, keeping the interface decoupled from full AST definitions.

## Integration points
Closely tied to `target.h` through `TargetCPP`, which exposes high-level C++ mangling selection. It also underpins backend symbol creation and linkage coordination across D, C++, and thunk/typeinfo emission.

## Risks
Mangling is ABI-sensitive. Any drift between these declarations, target ABI policy in `target.h`, and actual backend expectations can cause silent link failures rather than compile errors. Expression mangling also makes template and CTFE identities part of the interface surface.

## Test/build signals
Signals include successful linkage against generated symbols, stable mangled names across ABI modes, and correct typeinfo/thunk names for interop-heavy code.
