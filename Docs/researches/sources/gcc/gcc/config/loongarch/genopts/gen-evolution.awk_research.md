# Research: sources/gcc/gcc/config/loongarch/genopts/gen-evolution.awk

## Purpose
This AWK generator reads `isa-evolution.in` and emits one of three LoongArch ISA-evolution artifacts: a header, a C source file, or a definition-style macro file. It converts table rows describing CPUCFG bits, feature names, and ISA versions into generated declarations and lookup tables.

## Important APIs/Data Structures
- Per-record arrays populated during input scan:
  - `cpucfg_word`
  - `cpucfg_bit_in_word`
  - `name`
  - `orig_name`
  - `name_capitalized`
  - `isa_version_major`
  - `isa_version_minor`
  - `comment`
- Generator functions:
  - `copy_right_header`
  - `gen_cpucfg_map`
  - `gen_cpucfg_useful_idx`
  - `gen_evolution_decl`
  - `gen_full_header`
  - `gen_full_source`
  - `gen_full_def`
- Control variable `header_p` chooses output mode:
  - `1` for header
  - `0` for source
  - `2` for definition output

## Control Flow
- Input phase:
  - Each line stores CPUCFG word/bit, feature name, original name, uppercase/underscore-normalized name, parsed ISA major/minor version, and the trailing comment text.
- Output selection:
  - In `END`, the script dispatches to `gen_full_header`, `gen_full_source`, or `gen_full_def` according to `header_p`.
- Header generation flow:
  - emits a generated-file banner
  - emits a copied copyright block
  - guards the file with `LOONGARCH_EVOLUTION_H`
  - conditionally includes `options.h`
  - emits `cpucfg_map`, `cpucfg_useful_idx`, `N_CPUCFG_WORDS`, evolution enums, condition macros, and external declarations
- Source generation flow:
  - emits arrays defining feature masks, builtin macro names, and ISA introduction versions
- Definition generation flow:
  - emits `LARCH_ATTR_BOOL` entries parameterized by feature name, option mask, feature enum, ISA version, and priority token
- `gen_cpucfg_useful_idx` synthesizes and sorts the set of CPUCFG indices, seeding it with a fixed baseline `0 1 2 16 17 18 19` before merging discovered feature words.

## Dependencies
- AWK runtime with support for associative arrays, `toupper`, `split`, and formatted printing.
- Input file format of `isa-evolution.in`: first four whitespace-separated fields must be CPUCFG word, bit, feature name, and ISA version, followed by free-form comment text.
- Generated outputs reference GCC-side types/macros such as `HOST_WIDE_INT`, `OPTION_MASK_ISA_*`, `la_target.isa.evolution`, and `ARCH_LA64V*_*`.

## Integration Points
- This script is called by `genstr.sh` to produce:
  - `loongarch-evolution.h`
  - companion C data definitions
  - attribute-definition style output
- The generated header/source define feature masks and macro names that the LoongArch backend can use for option parsing, builtin macro emission, and CPU capability detection.
- The generated `LARCH_ATTR_BOOL` lines appear intended for later inclusion in attribute/option metadata.

## Risks
- The script assumes strict positional input formatting; malformed `isa-evolution.in` lines will produce wrong arrays without explicit validation.
- Feature names are normalized by replacing `-` with `_`; collisions are possible if two distinct original names normalize to the same token.
- `gen_cpucfg_useful_idx` uses a manual selection sort and a fixed seed list; incorrect seed maintenance or unexpected index values could skew generated table sizing.
- Output mode is controlled by an external `header_p` variable with numeric magic values, which is easy to misuse from wrappers.

## Test/Build Signals
- Successful generation requires AWK to run cleanly over `isa-evolution.in`.
- The generated header/source content references GCC symbols, so downstream compiler builds are a strong integration signal.
- Because the script emits deterministic banners and arrays, golden-file or diff-based regeneration checks are plausible build signals.
- There is no self-checking logic in the script; malformed input would likely be caught only when compiling generated outputs.
