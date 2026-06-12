# Research: sources/gcc/gcc/genoutput.cc

## Purpose

`genoutput.cc` is a GCC machine-description generator that reads `.md` RTL definitions and emits the target-side output metadata consumed by instruction recognition and assembly emission. Its primary products are the generated `insn_data` table, the shared `operand_data` table, helper output functions for complex templates, and a small runtime verifier for hard-register names embedded in constraints. It handles `DEFINE_INSN`, `DEFINE_PEEPHOLE`, `DEFINE_EXPAND`, and enough constraint definitions to validate operand constraint strings while generating output metadata.

## Important APIs/data structures

- `class data`
  Holds one generated instruction-like record: MD name, source location, code number, generator argument count, operand count, dup count, alternative count, operand table offset, output format, compact-syntax flag, and a fixed-size `operand[MAX_MAX_OPERANDS]` scratch array.
- `struct operand_data`
  Canonicalized operand description used to build the global `operand_data[]` table. Key fields are predicate, constraint, mode, number of alternatives, `address_p`, `strict_low`, `eliminable`, and `seen`.
- `output_prologue()`
  Prints the include preamble for the generated C++ output file.
- `scan_operands(data *, rtx, int, int)`
  Walks RTL patterns and records operand properties for `MATCH_OPERAND`, `MATCH_SCRATCH`, `MATCH_OPERATOR`, and `MATCH_PARALLEL`.
- `validate_insn_operands()` and `validate_insn_alternatives()`
  Enforce operand numbering continuity and constraint-alternative consistency before codegen.
- `place_operands()`
  Deduplicates operand sequences into the global operand pool using `operand_datas`, a `hash_table<operand_data_hasher>`.
- `process_template()`
  Interprets output templates as single strings, `@`-separated multi-alternative templates, or `*`-prefixed emitted C functions.
- `note_constraint()` and `mdep_constraint_len()`
  Build a minimal constraint-name index used only to parse machine-specific constraint tokens during validation.
- `output_operand_data()`, `output_insn_data()`, `output_get_insn_name()`
  Emit the final generated tables and helper accessor.

## Control flow

`main()` initializes a placeholder instruction entry via `init_insn_for_nothing()`, creates the operand deduplication hash table, initializes the MD reader with `init_rtx_reader_args()`, and prints the generated-file prologue. It then streams the machine description with `read_md_rtx(&info)` and dispatches by RTL definition kind.

For `DEFINE_INSN`, `gen_insn()` creates a `data` node, scans all pattern operands, derives aggregate counts via `get_pattern_stats()`, validates numbering and alternatives, performs some optab-specific checks, interns operand sequences with `place_operands()`, and converts the assembler template with `process_template()`.

For `DEFINE_PEEPHOLE`, `gen_peephole()` follows a similar path but only scans operands to determine counts and emits template handlers from peephole output strings. For `DEFINE_EXPAND`, `gen_expand()` records generator-facing operand metadata but leaves `output_format` as `INSN_OUTPUT_FORMAT_NONE`, since expands participate in generator tables rather than asm output.

Constraint forms are not fully lowered here; `note_constraint()` only records names and prefix relationships so `validate_insn_alternatives()` can tokenize machine-specific constraints correctly. After the MD stream ends, the file emits `operand_data[]`, `insn_data[]`, and `get_insn_name()`, then conditionally emits `verify_reg_names_in_constraints()` for checking builds if hard-register names like `{r0}` were seen while tokenizing constraints.

## Dependencies

- MD/RTL parsing and traversal: `read-md.h`, `gensupport.h`, `rtl.h`
- Diagnostics and fatal/error reporting: `errors.h`, `diagnostic-core.h`
- Target and backend declarations used by generated output: `backend.h`, `output.h`, `recog.h`, `tm-constrs.h`, `insn-codes.h`, `insn-attr.h`
- Hash-based operand deduplication: `hash-table.h`
- Predicate lookup for `allows_mem` inference: `lookup_predicate()` via predicate tables populated elsewhere
- Pattern statistics helpers such as `get_pattern_stats()` and compact-syntax tracking

## Integration points

- Generates the backend-side instruction metadata tables consumed through `recog.h`/`output.h`.
- Connects generated `insn_data[].genfun` entries to `gen_<name>` functions produced by other generators for named patterns.
- Shares constraint naming assumptions with `genpreds.cc`; this file only validates constraint spellings, while `genpreds.cc` emits the richer constraint API.
- Uses predicate definitions to compute operand capabilities like `allows_mem`, tying the output table layout to the predicate-generation pipeline.
- Emits runtime checking code guarded by `#if CHECKING_P`, so compiler checking builds can validate hard-register names that cannot be resolved statically here.

## Risks

- `MAX_MAX_OPERANDS` is a hard cap of 40; oversized machine descriptions fail generation rather than scaling dynamically.
- `validate_insn_alternatives()` depends on correct tokenization of machine-specific constraints. If the constraint catalog is incomplete or malformed, alternative counts can be misdiagnosed.
- `place_operands()` uses deduplicated subsequence reuse for the shared operand table. Incorrect equality or hashing would corrupt offsets across multiple instructions.
- `process_template()` performs several syntax-sensitive transformations, including compact-syntax unresolved-iterator detection and `@` alternative splitting. Template formatting edge cases can become generation-time fatals.
- Register-name checking is deferred to generated runtime code because this generator lacks full hard-register naming knowledge; invalid names may survive until a checking build executes the verifier.

## Test/build signals

- Generation fails with `FATAL_EXIT_CODE` if MD parsing fails, `stdout` errors occur, or `have_error` was raised during validation.
- Source locations are preserved in emitted comments and diagnostics through `file_location`, which is a strong signal that failures are expected to be actionable during target-port development.
- The generated file includes `verify_reg_names_in_constraints()` only under `CHECKING_P`, indicating a distinct validation path for debug/checking builds.
- Template validation emits warnings or errors for trailing whitespace, wrong alternative counts, unresolved iterator syntax, missing operands, repeated operands, and malformed constraints, so successful generation is already a meaningful structural correctness signal for the target MD.
