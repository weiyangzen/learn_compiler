# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/tools/compiler_version.mli

## Purpose
This interface exposes the package-local abstraction for OCaml compiler versions. It gives the tooling a typed vocabulary for known releases, version parsing, comparison, and simple self-tests without exposing the representation of `t` directly.

## Important APIs/data structures
Exported types include `extra_prefix = Plus | Tilde`, `extra_info = extra_prefix * string`, `t`. Representative value bindings are `v3_08_0 : t`, `v3_09_0 : t`, `v3_10_0 : t`, `v3_11_0 : t`, `v3_12_0 : t`, `v3_12_1 : t`.

## Control flow
As an interface, it does not execute logic itself, but it clearly defines the control surface used by callers: parse a version string with `of_string`, inspect components through accessors, compare versions with `compare`, and run a built-in sanity check through `test`. The many `vX_Y_Z` constants also show that callers can branch on enumerated known releases instead of reconstructing them ad hoc.

## Dependencies
The interface depends mainly on core OCaml types and the implementation behind abstract type `t`. It is intentionally self-contained so tools like `interface_dumper` can depend on version comparisons without importing broader build-system state.

## Integration points
This module is used by interface-generation tooling to choose version-specific behavior, especially where upstream compiler internals renamed or reorganized standard-library modules. Its abstract representation also makes it a stable contract boundary between parsing logic and higher-level dumping/generation code.

## Risks
The risk is version skew: once a new compiler release exists, the interface and implementation need synchronized updates or `of_string`/`is_known` may reject legitimate toolchains. Because `t` is abstract here, breakage often surfaces only when downstream logic depends on missing constants or mismatched ordering.

## Test/build signals
The `test` export is an explicit quality signal built into the API. Successful compilation of clients that compare against the declared `vX_Y_Z` constants is another indirect signal that the release table remains aligned with supported toolchains.
