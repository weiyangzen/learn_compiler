# Research: sources/gcc/gcc/config/arm/parsecpu.awk

## Purpose
This AWK script parses ARM CPU/FPU/architecture description input and generates several backend artifacts: C headers, C data tables, native-driver tables, machine-description fragments, option tables, and validation helpers. It is a generator and validator, not part of target runtime behavior.

## Important APIs/data structures
- Generation entry points: `gen_headers`, `gen_isa`, `gen_data`, `gen_comm_data`, `gen_native`, `gen_md`, `gen_opt`.
- Validation/query helpers: `check_cpu`, `check_fpu`, `check_arch`, `fatal`, `toplevel`, `print_isa_bits_for`.
- Internal associative arrays holding parsed state, including CPU, arch, FPU, feature, feature-group, implication, alias, option, vendor, and part metadata.
- Supported commands from `cmd`: `data`, `common-data`, `native`, `headers`, `isa`, `md`, `opt`, `chkcpu`, `chktune`, `chkfpu`, `chkarch`.

## Control flow
- `BEGIN` initializes parser state and requires `-v cmd=<...>`.
- Pattern actions parse a small domain-specific language with blocks such as `begin cpu`, `begin arch`, `begin fpu`, and statements like `isa`, `option`, `optalias`, `alias`, `vendor`, and `part`.
- `toplevel()` enforces block closure before allowing top-level declarations.
- `END` dispatches to one generator or checker based on `cmd`.
- Fatal validation guards reject malformed input, duplicate names, missing required fields, illegal implied-feature chains, unknown features, and unmatched block terminators.

## Dependencies
- Depends on an input description format compatible with `arm-cpus.in`, as mentioned in generated boilerplate.
- Consumes standard AWK features and GNU make/build rules that invoke it with different commands.
- Generates data consumed by driver-side code such as native CPU detection and by backend code needing enums, option tables, and ISA bit definitions.

## Integration points
- Generates read-only C fragments and headers that feed ARM target compilation.
- Generates native vendor/part tables used by driver-side host CPU detection.
- Generates machine-description and option fragments that connect directly to GCC option parsing and instruction scheduling metadata.
- Provides checker commands that can be used in build scripts to validate `-mcpu`, `-mtune`, `-mfpu`, and `-march` spellings.

## Risks
- The script uses many parallel associative arrays, so schema drift in the input language can create subtle generation bugs.
- Order-sensitive generated output and alias handling make accidental duplicates or renamed features high risk.
- The script explicitly rejects chained implied features, so extending the DSL may require careful redesign rather than incremental edits.

## Test/build signals
- Successful generation of headers, data tables, MD fragments, and option fragments is the first build signal.
- Checker commands returning `"error"` for invalid names and the original name for valid ones provide a simple validation surface.
- Diffs in generated artifacts are important review signals because many downstream files are generated from this script.
