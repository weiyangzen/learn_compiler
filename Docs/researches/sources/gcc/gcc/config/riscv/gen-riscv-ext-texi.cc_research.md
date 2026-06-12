# Research: sources/gcc/gcc/config/riscv/gen-riscv-ext-texi.cc

## Purpose
Generates Texinfo documentation for supported RISC-V extensions, including supported version numbers and short descriptions.

## Important APIs/data structures
- `struct version_t` with ordering and equality operators for deduplication.
- `print_ext_doc_entry(...)`.
- `main()` and a `DEFINE_RISCV_EXT` expansion over `riscv-ext.def`.

## Control flow
`main` prints a Texinfo table preamble, emits a special hand-written row for extension `g`, then iterates over all extension definitions and calls `print_ext_doc_entry`. That helper normalizes version lists through `std::set`, prints the extension token, its supported versions, and full-name/description text.

## Dependencies
Depends on `riscv-opts.h` for the `riscv_isa_spec_class` type reference in `version_t` and on `riscv-ext.def` for the actual extension inventory.

## Integration points
Pure documentation generator used during manual build steps. It translates backend metadata into GCC manual content, reducing drift between implementation tables and published docs.

## Risks
It intentionally ignores some metadata fields and only partially models version semantics. If extension definitions begin using richer versioning rules, the rendered documentation can become incomplete without compilation failing.

## Test/build signals
No local tests. Breakage appears as malformed Texinfo or stale/manual mismatches when rebuilding documentation.
