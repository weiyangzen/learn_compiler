# Research: sources/gcc/gcc/config/csky/csky_genopt.sh

## Purpose

`csky_genopt.sh` is a small generator script that emits `csky_tables.opt` from the declarative records in `csky_cores.def`. Its job is to transform the canonical architecture/core/FPU inventory into the `Enum` and `EnumValue` blocks GCC’s option machinery uses for `-mcpu=`, `-march=`, and `-mfpu=`.

## Important APIs and Data Structures

The script’s interface is simple:

- It expects one positional argument, used as a directory prefix for `csky_cores.def` (`$1/csky_cores.def`).
- It writes generated option-table text to standard output.

Its main “data structures” are three emitted enum sections:

- `Enum Name(csky_processor_type) Type(enum csky_processor_type)` for CPU names.
- `Enum Name(csky_arch) Type(int)` for architecture names.
- `Enum Name(csky_fpu) Type(enum csky_fpu_type)` for FPU names.

The extraction logic is implemented with three `awk` programs:

- `/^CSKY_CORE/` extracts CPU string names and internal enum suffixes.
- `/^CSKY_ARCH/` enumerates architectures in source order and assigns sequential integer values starting at zero.
- `/^CSKY_FPU/` extracts FPU string names and enum suffixes, then appends an extra synthetic `auto` value in `END`.

## Control Flow

The script runs linearly:

1. Print the header and CPU enum declaration with `cat <<EOF`.
2. Run an `awk` scan over `csky_cores.def` for `CSKY_CORE` entries and emit one `EnumValue` block per CPU.
3. Print the architecture enum declaration.
4. Run a second `awk` scan for `CSKY_ARCH` entries, incrementing a local `value` counter to assign `csky_arch` integer values in source order.
5. Print the FPU enum declaration.
6. Run a third `awk` scan for `CSKY_FPU` entries and append a final `auto` option in the `END` block.

There is no explicit error handling, so malformed input, missing files, or unexpected formatting surface as shell or `awk` failures, or worse, as silently malformed output.

## Dependencies

- The script depends on POSIX shell, `cat`, and `awk`.
- It depends textually on `csky_cores.def`; unlike C preprocessors, it does not understand macro expansion and instead tokenizes raw source lines with `-F'[(, \t]+'`.
- The generated output assumes GCC option infrastructure names like `TARGET_CPU_<enum>` and `TARGET_FPU_<enum>` exist elsewhere, typically via generated `csky_opts.h` and related `.opt` processing.
- Its output is consumed as `csky_tables.opt`, so build rules must invoke it in the correct working context and with the correct path prefix.

## Integration Points

- `csky_cores.def` is the authoritative source the script mines for user-visible option values.
- The generated `csky_tables.opt` complements `csky.opt`; together they define valid enum values and option parsing for the C-SKY backend.
- `csky.cc` later consumes the resulting enum values indirectly through options like `opts->x_csky_cpu_option`, `opts->x_csky_arch_option`, and `csky_fpu_index`.

## Risks

- The parser is intentionally lightweight and formatting-sensitive. Changes to macro indentation or argument structure in `csky_cores.def` can break extraction without any semantic awareness.
- Architecture values are implicit by source order. Reordering `CSKY_ARCH` entries changes `csky_arch` integer assignments.
- The script hard-codes `auto` only for FPUs, so backend code must stay aligned with that convention.
- There is no validation for duplicate names, invalid enum suffixes, or suspicious records in `csky_cores.def`.

## Test/Build Signals

- The primary build signal is whether regenerating `csky_tables.opt` succeeds and the resulting file is accepted by GCC’s option-file processing.
- Behavioral signals include successful parsing of `-mcpu=...`, `-march=...`, and `-mfpu=...` values generated from this script.
- Diffing regenerated `csky_tables.opt` after edits to `csky_cores.def` is an important maintenance signal because ordering and spelling changes directly affect option enums.
- The presence of the final `auto` FPU value is a concrete integration signal: `csky.cc` relies on `TARGET_FPU_auto` handling during option override.
