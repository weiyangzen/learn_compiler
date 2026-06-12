# Research: sources/gcc/gcc/config/mips/genopt.sh

## Purpose
This script generates `mips-tables.opt` entries from `mips-cpus.def`, producing option enumerations for `-march=`, `-mtune=`, and `-mips`.

## Important APIs/Data Structures
- Emits static preamble text for `Enum` and `EnumValue` blocks.
- Uses an `awk` program to parse `MIPS_CPU(...)` entries from `mips-cpus.def`.
- Helper functions inside `awk`: `write_one_arch_value`, `write_arch_value_maybe_k`, and `write_all_arch_values`.
- Special predefined values include `from-abi` and `native`.

## Control Flow
The shell script prints a fixed header, then the `awk` program scans `mips-cpus.def`. For each `MIPS_CPU` entry, it emits the canonical CPU name plus accepted aliases, including `k` suffix replacements for names ending in `000` and numeric/`r`-prefixed variants matching GAS behavior.

## Dependencies
- Depends directly on the format and ordering of `mips-cpus.def`.
- Requires standard shell plus `awk`.

## Integration Points
- Sits in the build-generation pipeline for MIPS option tables.
- Keeps GCC option parsing aligned with GAS CPU-name acceptance rules, as noted in the comments.

## Risks
- The parser assumes a specific `MIPS_CPU` macro format and simple tokenization; structural changes to `mips-cpus.def` could break generation.
- Alias-generation rules are duplicated logic that must stay aligned with GAS and other MIPS option-handling code.

## Test/Build Signals
Signals include successful regeneration of `mips-tables.opt`, stable enum output, and option-parsing tests that accept the documented canonical and alias CPU names.
