# Chunk Research: chunk_97b44829e6f9_0002

Source path: `sources/gcc/gcc/optabs.cc`  
Line range: 8438-8692

## Scope Notes

This chunk starts inside the private operand-legitimization routine `maybe_legitimize_operand`, beginning at the tail of the `EXPAND_CONVERT_TO` case and covering `EXPAND_CONVERT_FROM`, address, integer, and undefined-input handling. It then covers the public helper `create_convert_operand_from_type`, the reusable-operand predicate `can_reuse_operands_p`, the operand-array legitimizer `maybe_legitimize_operands`, and the generator/emitter wrappers `maybe_gen_insn`, `maybe_expand_insn`, `maybe_expand_jump_insn`, `expand_insn`, and `expand_jump_insn`.

The range ends exactly after `expand_jump_insn`; later optab utilities are outside this chunk.

## APIs

- `create_convert_operand_from_type(class expand_operand *op, rtx value, tree type)`: initializes `op` as an `EXPAND_CONVERT_FROM` input using `TYPE_MODE(type)` and `TYPE_UNSIGNED(type)`.
- `maybe_legitimize_operands(enum insn_code icode, unsigned int opno, unsigned int nops, class expand_operand *ops)`: attempts to make a contiguous operand slice match `insn_data[icode]`, mutating `ops[i].value` on success and rolling back emitted RTL setup on failure.
- `maybe_gen_insn(enum insn_code icode, unsigned int nops, class expand_operand *ops)`: validates operand count against `insn_data[icode].n_generator_args`, legitimizes operands starting at operand 0, and calls the target generator function `GEN_FCN(icode)` for arities 0 through 11.
- `maybe_expand_insn(enum insn_code icode, unsigned int nops, class expand_operand *ops)`: calls `maybe_gen_insn`; if a pattern is produced, emits it with `emit_insn`.
- `maybe_expand_jump_insn(enum insn_code icode, unsigned int nops, class expand_operand *ops)`: jump-instruction variant that emits with `emit_jump_insn`.
- `expand_insn(enum insn_code icode, unsigned int nops, class expand_operand *ops)`: mandatory version of `maybe_expand_insn`; reaches `gcc_unreachable()` if expansion fails.
- `expand_jump_insn(enum insn_code icode, unsigned int nops, class expand_operand *ops)`: mandatory jump variant of `maybe_expand_jump_insn`.

Private helpers visible here:

- The tail of `maybe_legitimize_operand(...)`: handles conversion-from, address, integer, and undefined-input operand types before a final predicate check.
- `can_reuse_operands_p(...)`: decides whether a previously legitimized operand result can be copied for a later operand with the same original value and compatible requirements.

## Control Flow

The visible portion of `maybe_legitimize_operand` shares the `input:` label from the preceding chunk. `EXPAND_CONVERT_TO` converts the value to the requested operand mode and falls through to input validation at line 8438.

For `EXPAND_CONVERT_FROM`, the routine first derives the source mode from `GET_MODE(op->value)` when possible; otherwise it requires the caller-provided `op->mode` to be non-`VOIDmode`. It reads the target operand mode from `insn_data[icode].operand[opno].mode`. If the target operand is a vector mode and the source is scalar, it converts numerically to the vector element mode first. It then broadcasts the scalar to the vector mode when the instruction operand mode still differs. After these transformations it jumps to common input handling, which validates the mode and either accepts the value with `maybe_legitimize_operand_same_code` or copies it into a mode register.

`EXPAND_ADDRESS` converts `op->value` with `convert_memory_address` to the scalar integer address mode stored in `op->mode`, then uses common input handling. `EXPAND_INTEGER` reads the target operand mode from `insn_data`; if the stored `poly_int64` constant exactly truncates to that mode, it creates a constant RTX with `gen_int_mode` and uses common input handling. Otherwise it falls out of the switch and performs only a final `insn_operand_matches` check against the current `op->value`.

`EXPAND_UNDEFINED_INPUT` uses a `SCRATCH` RTX as the preferred representation of an undefined value. If the target operand predicate rejects the scratch, the code allocates an uninitialized pseudo register with `gen_reg_rtx(op->mode)` and routes through common input handling. If the scratch is accepted, the function returns true immediately.

`can_reuse_operands_p` first rejects operands with different expansion types, caller modes, or target instruction operand modes. It then applies type-specific rules: outputs and undefined inputs are never reusable; fixed, ordinary input, address, and integer operands are reusable; conversion operands are reusable only when the signedness flag also matches.

`maybe_legitimize_operands` records `get_last_insn()` before touching operands and stores each operand's original value in an alloca vector. For each operand, it linearly scans earlier operands. Reuse requires compatible operand requirements, `rtx_equal_p` equality of the original inputs, a nonnull already-legitimized value, and acceptance of that value by the later operand predicate. A reusable value is copied with `copy_rtx`; otherwise the operand is legitimized independently by `maybe_legitimize_operand`. On any failure, the function calls `delete_insns_since(last)` and returns false.

`maybe_gen_insn` asserts that `nops` matches the generated pattern's argument count. After successful operand legitimization, it dispatches through a switch over `nops` and directly calls `GEN_FCN(icode)` with `ops[0].value` through `ops[10].value`. Any arity above 11 reaches `gcc_unreachable()`.

The emitter wrappers are thin: the maybe-variants return false when `maybe_gen_insn` returns null; the mandatory variants convert false into `gcc_unreachable()`.

## State Mutations

- `maybe_legitimize_operand` mutates `op->value` for conversion-from, address conversion, integer materialization, undefined-input pseudo allocation, and any common input-register copy. It may also emit setup RTL indirectly through conversion, broadcast, address, and copy helpers.
- `maybe_legitimize_operands` mutates each `ops[i].value` in place and may reuse an earlier transformed operand value for later tied/equal operands.
- `maybe_legitimize_operands` preserves instruction-stream state on failure by deleting instructions emitted after its saved `last` instruction.
- `maybe_gen_insn` leaves successfully legitimized operand values in `ops`; callers observe output operand allocation and input copies through the same array.
- `maybe_expand_insn` and `maybe_expand_jump_insn` append the generated pattern to the current RTL instruction stream with either normal-insn or jump-insn emission.
- `expand_insn` and `expand_jump_insn` do not add new state beyond their maybe-variants, but they intentionally make failure unrecoverable.

## Dependencies

This chunk depends on `class expand_operand` and `enum expand_operand_type` from `optabs.h`, especially the fields `type`, `unsigned_p`, `target`, `mode`, `value`, and `int_value`.

Target instruction metadata comes from `insn_data[(int) icode]`, including operand modes, predicate matching via `insn_operand_matches`, and `n_generator_args`. Pattern construction depends on generated backend functions reached through `GEN_FCN(icode)`.

RTL and mode helpers used here include `GET_MODE`, `VOIDmode`, `VECTOR_MODE_P`, `GET_MODE_INNER`, `convert_modes`, `convert_to_mode` from the preceding visible case, `expand_vector_broadcast`, `convert_memory_address`, `as_a<scalar_int_mode>`, `known_eq`, `trunc_int_for_mode`, `gen_int_mode`, `gen_reg_rtx`, `copy_to_mode_reg`, `copy_rtx`, `rtx_equal_p`, `get_last_insn`, `delete_insns_since`, `emit_insn`, and `emit_jump_insn`.

The code also depends on GCC assertion/control helpers such as `gcc_assert`, `gcc_unreachable`, and `XALLOCAVEC`.

Known callers visible elsewhere in `optabs.cc` and nearby files use these helpers to expand arithmetic, vector comparisons, vector shifts, compare operands, indirect jumps, switch lowering (`casesi`), and builtin/explow operand preparation. Public declarations for the exported helpers are in `optabs.h`.

## Risks And Edge Cases

- The chunk begins mid-case in `maybe_legitimize_operand`; the exact behavior of common `input:` handling and the start of `EXPAND_CONVERT_TO` are defined immediately before this range.
- `EXPAND_CONVERT_FROM` relies on callers to provide a non-`VOIDmode` mode when `op->value` has no mode. A missing mode triggers an assertion rather than recoverable failure.
- Vector conversion-from handling assumes the only allowed post-conversion mismatch is scalar-to-vector broadcast. Any other mismatch reaches `gcc_assert(VECTOR_MODE_P(imode) && !VECTOR_MODE_P(mode))`.
- `EXPAND_ADDRESS` casts `mode` to `scalar_int_mode`; callers must create address operands with an appropriate integer mode.
- `EXPAND_INTEGER` only materializes the integer when exact truncation to the target mode is known. If not, it falls back to predicate matching of the existing `MAX_MODE_INT` constant created by `create_integer_operand`, which may or may not satisfy the backend predicate.
- Undefined inputs deliberately allow either `SCRATCH` or an uninitialized pseudo. Backend predicates that accept scratch get a different representation than those that require a register.
- Operand reuse intentionally excludes outputs and undefined inputs. Reusing either would tie state that should remain distinct.
- Reuse uses `copy_rtx(ops[j].value)` after checking predicate acceptance for the later operand. This preserves operand equality for tied inputs while avoiding shared mutable RTX structure where copying matters.
- Failure rollback in `maybe_legitimize_operands` deletes emitted instructions since the entry snapshot, but `ops[i].value` mutations are not restored. Callers should treat operand arrays as modified after a failed maybe call.
- `maybe_gen_insn` only supports generated instruction functions with up to 11 operands. Higher arity would assert unreachable even if metadata allowed it.
- The mandatory wrappers are only safe when the caller has already established that the target instruction pattern must be valid for the prepared operands.

## Unresolved Cross-Chunk References

- Lines immediately before 8438 define `maybe_legitimize_operand_same_code`, the start of `maybe_legitimize_operand`, the `input:` label, and the `EXPAND_FIXED`, `EXPAND_OUTPUT`, `EXPAND_INPUT`, and `EXPAND_CONVERT_TO` setup paths.
- `create_integer_operand` is defined just before this chunk and determines the fallback `op->value` used when `EXPAND_INTEGER` cannot exactly truncate to the target mode.
- `optabs.h` defines the construction helpers that callers use to populate `expand_operand` arrays before this chunk processes them.
- Backend-generated `insn_data`, operand predicates, and `GEN_FCN` implementations are outside this source file; their modes, predicate behavior, and arities determine whether this generic expansion layer succeeds.
- Callers outside this chunk decide whether failed maybe-expansion is recoverable, whether mutated operands may be reused after failure, and whether mandatory `expand_*` wrappers are appropriate.
