# Research: sources/gcc/gcc/mkconfig.sh

## Purpose
Generates GCC configuration headers such as `config.h`, `tconfig.h`, `bconfig.h`, `tm.h`, `libgcc_tm.h`, and `tm_p.h` from environment-supplied macro and include lists.

## Important APIs/data structures
- Environment inputs: `DEFINES`, `HEADERS`, and optionally `TARGET_CPU_DEFAULT`.
- Derived values: `output`, `header_guard`, and `postpone_defaults_h`.
- Emits special-case content for `config.h` and `tm.h`.

## Control flow
- Validates that an output filename was supplied.
- Writes to a temporary `${output}T` file, beginning with include guards.
- Optionally emits a `GENERATOR_FILE` misuse check for `config.h`.
- Expands environment-provided macro definitions, includes auto-generated and target headers, and conditionally postpones `defaults.h`.
- For `tm.h`, appends `insn-flags.h` and `insn-modes.h` includes under guarded conditions.
- Uses `cmp` to avoid rewriting unchanged outputs, then creates a `cs-$output` stamp file.

## Dependencies
- Standard shell utilities: `sed`, `cmp`, `mv`, `rm`, `echo`, and `cat`.
- Relies on make/build machinery to populate the environment variables correctly.

## Integration points
- Feeds directly into GCC's generated configuration-header pipeline.
- The resulting `tm.h` is included by `gcc/main.cc` and many other core files.

## Risks
- Build correctness depends on environment variables being well-formed; malformed `DEFINES` or `HEADERS` can generate broken headers.
- The script rewrites files atomically enough for normal builds, but uses simple temp naming without extra isolation.

## Test/build signals
- The main signal is whether generated headers compile and whether unchanged files are preserved to avoid unnecessary rebuilds.
- The `cs-$output` stamp file is part of make-level build signaling.
