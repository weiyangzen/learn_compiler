# Research: sources/gcc/gcc/optabs.h

## Purpose
`optabs.h` is the public interface for RTL expansion through optabs. It defines operand descriptors and declares the helper APIs that turn generic operations into target instructions, widened sequences, libcalls, comparisons, vector operations, and atomic expansions.

## Important APIs/data structures
- `enum expand_operand_type` and `class expand_operand` describe operands passed to low-level instruction expansion.
- Inline builders such as `create_fixed_operand`, `create_output_operand`, `create_input_operand`, `create_convert_operand_to`, `create_convert_operand_from`, and `create_address_operand` normalize operand setup.
- `enum optab_methods` controls fallback policy: direct only, libcall, widen, libcall+widen, or must-widen.
- Major expansion APIs include `expand_binop`, `expand_unop`, `expand_simple_binop`, `expand_ternary_op`, `expand_twoval_*`, `emit_cmp_and_jump_insns`, `emit_conditional_move`, `expand_vec_perm_*`, `expand_atomic_*`, and `maybe_expand_insn`.

## Control flow
- This header contains only inline operand initialization plus declarations.
- Typical call flow is: build `expand_operand` records, choose an `optab`/`insn_code`, then use `maybe_*` or `expand_*` helpers to emit RTL or fall back to widening/libcalls.
- Comparison and atomic helpers split into specialized subflows rather than one generic dispatcher.

## Dependencies
- Includes `optabs-query.h`, `optabs-libfuncs.h`, `vec-perm-indices.h`, and later `insn-config.h`.
- Uses GCC core types such as `rtx`, `rtx_insn`, `machine_mode`, `tree`, `profile_probability`, `vec_perm_builder`, `memmodel`, and `HARD_REG_SET`.

## Integration points
- Sits between generic middle-end expansion and target-specific instruction patterns.
- Consumes the optab namespace described by `sources/gcc/gcc/optabs.def`.
- The `maybe_gen_insn`/`maybe_expand_insn` family is a direct integration point with generated `insn_code` tables and operand predicates.

## Risks
- Mode/value mismatches in `expand_operand` setup can miscompile or force unnecessary fallback paths.
- Many APIs rely on callers to pass consistent modes, signedness, and target operands; the interface is powerful but low-level.
- The `insn-config.h must be included before optabs.h` check shows include-order sensitivity.

## Test/build signals
- Build signal is broad: this header is consumed across RTL expansion code, so declaration drift breaks many translation units.
- There are no local tests here; confidence comes from compiler bootstrap, target builds, and backend expansion regression tests.
