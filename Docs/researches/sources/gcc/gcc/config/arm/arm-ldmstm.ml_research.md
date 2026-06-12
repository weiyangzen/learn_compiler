# Research: sources/gcc/gcc/config/arm/arm-ldmstm.ml

## Purpose
This OCaml generator emits ARM `ldm`/`stm` instruction patterns and related peephole optimizations into `ldmstm.md`. It centralizes repetitive RTL pattern generation for multiple addressing modes, register counts, Thumb variants, and constant-store/load combine cases.

## Important APIs/data structures
- Algebraic types `amode = IA | IB | DA | DB` and `optype = IN | OUT | INOUT` model addressing and operand update behavior.
- Formatting helpers such as `string_of_addrmode`, `initial_offset`, `final_offset`, `destreg`, and `reg_predicate` compute RTL naming and offset details.
- Writers like `write_ldm_set`, `write_stm_set`, `write_pattern_1`, `write_ldm_pattern`, and `write_stm_pattern` emit `define_insn` forms.
- Peephole generators such as `write_ldm_peephole`, `write_stm_peephole`, and `write_const_stm_peephole_*` emit `define_peephole2` rules that call backend helpers like `gen_ldm_seq`.

## Control flow
- The file builds small string/offset helpers first, then recursively prints register-set lists for pattern bodies.
- `patterns()` iterates register counts `4, 3, 2` and all four addressing modes, emitting load/store forms with and without writeback, then appending peepholes.
- Thumb support is filtered through `can_thumb` and `target`, which reject unsupported addressing/update combinations before emission.

## Dependencies
- Requires an OCaml toolchain during regeneration, but generated output is checked into/consumed by GCC build machinery.
- Assumes GCC machine description conventions and helper predicates such as `load_multiple_operation`, `gen_ldm_seq`, and `gen_stm_seq`.

## Integration points
- Produces `gcc/config/arm/ldmstm.md`, which is then compiled into the ARM machine description.
- Encodes backend policy for predicability attributes, Thumb restrictions, and peephole eligibility.

## Risks
- Generator bugs replicate across many emitted patterns, making failures broad rather than local.
- Thumb legality is partly encoded by comments plus predicate assumptions; backend changes could invalidate generator assumptions.
- Manual edits to generated `ldmstm.md` would be overwritten, so the generator is the real maintenance point.

## Test/build signals
- Regeneration followed by ARM backend build is the immediate build signal.
- Instruction selection and peephole tests for multi-register loads/stores validate the generated RTL.
- Mismatches often appear as md-reader failures, missing insn codes, or changed codegen in ARM regression tests.
