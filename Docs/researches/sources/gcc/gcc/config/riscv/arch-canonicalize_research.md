# Research: sources/gcc/gcc/config/riscv/arch-canonicalize

## Purpose
Canonicalizes RISC-V architecture strings, resolves implied extensions from `.def` files, recognizes profile names, and offers dump/selftest modes used by other RISC-V build tooling.

## Important APIs/data structures
- Global policy constants: `SUPPORTED_ISA_SPEC`, `CANONICAL_ORDER`, and `LONG_EXT_PREFIXES`.
- Parsers `parse_define_riscv_ext`, `parse_macro_arguments`, `parse_dep_exts`, and `parse_def_file`.
- Dependency resolution via `IMPLIED_EXT`, `resolve_dependencies`, and `evaluate_conditional_dependency`.
- Entry points `arch_canonicalize`, `dump_all_extensions`, and `run_unit_tests`.

## Control flow
Startup loads extension metadata from `riscv-ext.def` and profile names from `riscv-profiles.def`. For normal use, `arch_canonicalize` splits the arch string into base ISA, one-letter extensions, and long extensions, injects `g` expansion and implied dependencies, orders them canonically, and prints the normalized string. Alternate CLI paths dump parsed extension relationships or run embedded tests.

## Dependencies
Depends on Python stdlib modules plus local definition files, especially `riscv-ext.def` and nested includes. Conditional dependency handling contains explicit special cases for `zcf`, `zcd`, `c`, and `zca`.

## Integration points
Used directly by `multilib-generator` and likely by configure/build scripts that need canonical `-march` forms. Its parsing logic must track the shape of `DEFINE_RISCV_EXT` macros in the definition files.

## Risks
The `.def` parser is intentionally lightweight and therefore brittle around unusual comments, nested constructs, or new dependency encodings. Conditional dependency evaluation is partly hardcoded, so new extension rules can silently become wrong until explicit support is added.

## Test/build signals
This script at least contains a `--selftest` path, unlike most files in this batch. Failures would show up in selftests, incorrect multilib expansion, or miscanonicalized `-march` strings during configure/build.
