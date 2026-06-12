# Research: sources/gcc/gcc/genemit.cc

## Purpose
`genemit.cc` is the main instruction-emission generator. It reads the machine description and produces C++ functions such as `gen_<name>`, `gen_split_<n>`, `gen_peephole2_<n>`, overload-selection helpers, and clobber helpers that construct RTL or instruction sequences.

## Important APIs/Data Structures
- `queue`: `vec<md_rtx_info>` of MD entries that need generated functions.
- `nofail_optabs[NUM_OPTABS]`: marks optabs whose `define_expand` code must not invoke `FAIL`.
- Clobber tracking:
  - `struct clobber_pat` groups common trailing clobber patterns.
  - `struct clobber_ent` links instruction code numbers to a clobber group.
- `struct generator`: encodes RTL patterns into compact tables and emits helper arrays/functions through `add_uint`, `add_exp`, `add_vec`, `gen_table`, `gen_exp`, `gen_emit_seq`.
- Queueing/generation helpers:
  - `maybe_queue_insn`
  - `queue_expand`
  - `queue_split`
  - `start_gen_insn`
  - `gen_insn`, `gen_expand`, `gen_split`
  - `emit_c_code`
  - `output_add_clobbers`, `output_added_clobbers_hard_reg_p`, `output_peephole2_scratches`
- Overload support: `handle_overloaded_code_for`, `handle_overloaded_gen`.

## Control Flow
`main` initializes the MD reader, optionally opens extra output files through `-O...` handling, marks no-fail optabs from `internal-fn.def`, and scans the full machine description. `DEFINE_INSN` entries are analyzed by `maybe_queue_insn`, which both records shared trailing clobber patterns and enqueues named patterns. `DEFINE_EXPAND`, `DEFINE_SPLIT`, and `DEFINE_PEEPHOLE2` are validated and queued separately. After the scan, the generator round-robins queued entries across output files via `choose_output`, emits a source-location comment, and dispatches to `gen_insn`, `gen_expand`, or `gen_split`.

`gen_insn` computes pattern statistics, materializes the instruction body through `generator(info).gen_exp`, and returns `expand_rtx(...)`. `gen_expand` either emits a fast single-insn path or builds a sequence with `start_sequence`, optional handwritten C code, and `complete_seq(...)`. `gen_split` and `gen_peephole2` emit sequence-building functions and, for peephole2, allocate scratch registers with `peep2_find_free_register`. After all queued functions are emitted, `main` writes shared clobber helpers and overload-dispatch helpers, then closes every output file.

## Dependencies
- Generator headers: `bconfig.h`, `system.h`, `coretypes.h`, `tm.h`, `rtl.h`, `errors.h`, `read-md.h`, `gensupport.h`.
- Generated output includes a large backend set: `backend.h`, `predict.h`, `tree.h`, `rtl.h`, `emit-rtl.h`, `insn-codes.h`, `optabs.h`, `recog.h`, `reload.h`, `target.h`, and more.
- Uses shared MD utilities such as `get_pattern_stats`, `add_implicit_parallel`, `find_optab`, `choose_output`, `rtx_reader_ptr->get_overloads()`.
- Consumes `internal-fn.def` to initialize `nofail_optabs`.

## Integration Points
- Central producer for `gen_*` RTL-construction routines used throughout GCC's expand and split paths.
- Shares code-number and pattern-statistics contracts with `insn_data`, `GEN_FCN`, `CODE_FOR_*`, `expand_rtx`, and `complete_seq`.
- Clobber helpers bridge recognition-time pattern properties to emission-time reconstruction of trailing clobbers.
- Overload helpers connect iterator-expanded MD patterns to runtime selection of the right `CODE_FOR_*` and `gen_*` implementation.

## Risks
- The file encodes many assumptions about MD pattern forms: trailing clobbers must be grouped at the end, scratch numbering in `define_expand` must exceed normal operands, and overload groups must agree on operand conventions.
- `emit_c_code` injects raw MD C code into generated functions; errors there surface late during target compilation.
- Round-robin multi-file output means generated symbol placement depends on queue order and chosen outputs.
- Synchronization with other components is manual in places: clobber logic, overload logic, and `GEN_FCN` expectations must stay aligned with runtime code.

## Test/Build Signals
- Strong validation: malformed `define_expand`/`define_split` patterns call `fatal_at`.
- Successful generation requires MD parsing, optional output file creation, and all file closes succeeding.
- Useful build signals include successful compilation of the generated emission sources and absence of runtime assertions such as mismatched `n_generator_args`.
