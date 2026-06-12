# Research: sources/gcc/gcc/optc-save-gen.awk

## Purpose
`optc-save-gen.awk` generates the C implementation for saving, restoring, printing, comparing, hashing, and freeing optimization and target-option state. It turns option metadata into concrete `cl_optimization_*` and `cl_target_option_*` routines.

## Important APIs/data structures
- Generated routines include `cl_optimization_save`, `cl_optimization_restore`, `cl_optimization_print`, `cl_optimization_print_diff`, `cl_target_option_save`, and `cl_target_option_restore`, with more target/optimization helpers in the later output.
- The script classifies variables by storage class (`int`, `short`, `char`, `enum`, `string`, other) to mirror structure layout and explicit-mask packing.
- It uses option metadata queries such as `flag_set_p`, `var_name`, `var_type_struct`, `opt_args("Mask")`, and `opt_args("InverseMask")`.

## Control flow
- All generation is done in the `END` block.
- It emits includes first, then scans options to detect which variables participate in optimization or target save/restore.
- It groups fields by type, emits save code, emits explicit-mask packing/unpacking logic, then emits restore and diagnostic-printing helpers.
- For target options it also threads through target hooks like `targetm.target_option.save` and `targetm.override_options_after_change`.

## Dependencies
- Depends on `opt-functions.awk` and `opt-read.awk` for parsed option metadata.
- Generated code includes a wide middle-end header set: `opts.h`, `flags.h`, `target.h`, hashing support, trees/GIMPLE, CFG, streamer, cgraph, and IPA headers.

## Integration points
- The generated functions are the persistence layer behind per-function optimization snapshots and target-option snapshots.
- They interact with the structures declared by `sources/gcc/gcc/opth-gen.awk` output.
- Runtime code that changes options mid-compilation depends on the explicit-mask semantics emitted here.

## Risks
- Mask packing order must match the generated structure layout exactly; any mismatch corrupts restore behavior.
- String options are encoded in `opts_set` via `""` versus `nullptr`, which is compact but easy to misunderstand.
- The script duplicates complex type bucketing for optimization and target state, so generator maintenance is error-prone.

## Test/build signals
- Build signal is successful generation/compilation of the save/restore source and correct interaction with GTY-declared structs.
- No local selftests exist; failures tend to appear as option-state corruption, bad dumps, or target override regressions.
