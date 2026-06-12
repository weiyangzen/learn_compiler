# Research: sources/gcc/gcc/config/riscv/pipeline-checker

## Purpose
Checks that a RISC-V pipeline model consumes every relevant instruction `type` declared by the base machine description, excluding types already covered by tune-independent reservations.

## Important APIs/data structures
- S-expression parser helpers `remove_line_comments`, `tokenize_sexpr`, `parse_sexpr`, and `parse_md_file`.
- AST walkers `find_define_attr_type`, `get_consumed_type`, and `has_tune_attr`.
- Validation entry points `get_available_types`, `check_pipemodel`, and `main`.

## Control flow
`main` selects a base MD file (default sibling `riscv.md`), parses both the base MD and the pipeline model into nested Python lists, extracts all declared `define_attr "type"` values, computes tune-independent coverage from the base MD, computes consumed types from the target pipemodel, and errors out if any remaining base types are uncovered.

## Dependencies
Depends only on Python stdlib and the structure of GCC `.md` files. The tokenizer has explicit support for quoted strings and balanced `{...}` C code blocks embedded in machine descriptions.

## Integration points
Useful as a maintenance tool for new tune models and pipeline descriptions. It verifies consistency between the central `type` taxonomy and per-core scheduling models.

## Risks
The parser is intentionally shallow and assumes GCC MD syntax patterns it knows about. Unusual constructs or future syntax expansions could confuse type extraction. The coverage rule also depends on the precise interpretation of tune-less reservations.

## Test/build signals
No dedicated self-tests are embedded, but the tool is itself a validator. Successful runs against known pipemodels are the main signal; failures are explicit and list missing types.
