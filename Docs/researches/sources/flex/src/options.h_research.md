# Research: sources/flex/src/options.h

## Purpose
This header declares the public option table and the enum values returned by command-line option scanning. It is the shared contract between the low-level scanner in `scanopt.c` and the semantic option handling in `main.c`.

## Important APIs/Data Structures
- Exported declaration:
  - `extern optspec_t flexopts[];`
- Central enum:
  - `enum flexopt_flag_t`
- The enum covers:
  - compatibility and compression flags
  - output-path and backend selection flags
  - table serialization flags
  - warnings, tracing, and version/help flags
  - feature-pruning flags for generated `yy*` APIs

## Control Flow
1. `options.c` populates `flexopts[]` using these enum values.
2. `scanopt.c` returns one of these positive integers to callers.
3. `main.c` interprets the returned enum and mutates generator state accordingly.
4. The same semantic option space is mirrored by `%option` processing in `scan.l`.

## Dependencies
- Includes `scanopt.h` for `optspec_t`.
- Must match the semantic handling code in `main.c` and the `%option` tokens/actions in `scan.l`.

## Integration Points
- Serves as the stable bridge between argv parsing and generator configuration.
- Any extension to `flex` CLI behavior typically starts by adding a new enumerator here, a table entry in `options.c`, and logic in `main.c`.

## Risks
- The enum values are used as scanopt return codes and therefore must stay positive and unique.
- Because the file is a shared contract, reorderings or accidental reuse can break option dispatch in non-obvious ways.
- It is easy for `%option` support in `scan.l` to lag behind this header because the linkage is by convention, not compiler-enforced mapping.

## Test/Build Signals
- Build-time signal is straightforward: the rest of the CLI stack will not compile if declarations drift too far.
- Runtime coverage comes indirectly from all tests that invoke `flex` with command-line switches or scanner-source `%option` directives.
