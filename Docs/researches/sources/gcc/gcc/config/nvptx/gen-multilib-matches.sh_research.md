# Research: sources/gcc/gcc/config/nvptx/gen-multilib-matches.sh

## Purpose
This script computes NVPTX `MULTILIB_MATCHES` mappings so requests for unsupported `-misa=sm_*` library variants are redirected to sensible built variants, usually the next-lower compatible SM.

## Important APIs/data structures
- Reads the architecture list from `nvptx-sm.def`.
- `print_multilib_matches(sms, default, list)`: core mapping algorithm.
- `selftest()`: parses a directive-driven test file `gen-multilib-matches-tests`.
- Emits mappings in GCC make/spec syntax such as `.=misa?sm_35` or `misa?sm_53=misa?sm_61`.

## Control flow
The main algorithm first finds the lowest built variant, then walks the full SM list in order. For each SM it decides whether the variant is the default, explicitly built, or should map to a fallback. The script either runs `selftest` for `--selftest` or prints a makefile assignment for normal use.

## Dependencies
- POSIX shell, `grep`, `sed`, `expr`.
- Depends on `nvptx-sm.def`.
- Optional dependency on `gen-multilib-matches-tests` for self-testing.

## Integration points
- Used in NVPTX multilib configuration generation during toolchain build setup.
- Encodes policy about backward-compatible library selection across GPU architectures.

## Risks
- The mapping policy is subtle and easy to regress if SM ordering or default handling changes.
- String-based list membership checks depend on stable token formatting like `sm_80`.
- If the selftest file is not run in CI, regressions may only appear in multilib link selection.

## Test/build signals
- The built-in `--selftest` mode is the strongest direct validation signal in this file.
- Build-time checks should cover different default/list combinations and confirm the emitted `multilib_matches := ...` line.

