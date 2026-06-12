# Research: sources/gcc/gcc/genpeep.cc

## Purpose

`genpeep.cc` generates the target-specific `peephole()` function from `DEFINE_PEEPHOLE` machine-description entries. The produced function scans linear instruction sequences after reload, matches legacy peephole patterns against RTL, checks optional C conditions, rewrites the first instruction to carry captured operands, deletes the rest of the matched window, and returns the next instruction to continue scanning.

## Important APIs/data structures

- `struct link`
  Represents a path from the current root pattern node to a subexpression. `pos` is the operand slot and `vecelt` distinguishes scalar child access from vector element access.
- `max_opno`
  Tracks the highest operand number seen across all peephole definitions so the generated `peep_operand[]` array is sized correctly.
- `n_operands`
  Tracks the operand count for the peephole currently being emitted.
- `gen_peephole(md_rtx_info *)`
  Emits one generated matching block for a single `DEFINE_PEEPHOLE`.
- `match_rtx(rtx, link *, int)`
  Recursive code generator that emits runtime pattern-matching tests for a specific RTL subtree.
- `print_path(link *)`
  Reconstructs a C expression like `XEXP(...)` or `XVECEXP(...)` that navigates from `pat` to the current subtree.
- `print_code(RTX_CODE)`
  Prints uppercased RTL opcode names for generated comparisons.

## Control flow

`main()` initializes the MD reader, prints the generated file prologue and all required backend includes, declares `peep_operand[]`, and starts emitting the `peephole(rtx_insn *ins1)` function. The generated function begins with an early-out that rejects instruction starts immediately followed by a barrier.

The generator then streams the machine description with `read_md_rtx(&info)`. Only `DEFINE_PEEPHOLE` forms are processed; everything else is ignored. For each peephole, `gen_peephole()` emits code that walks forward across the required number of instructions, skipping notes and ignorable `USE`/`CLOBBER` nonjump insns, and aborting on labels, barriers, or end-of-stream.

For each pattern in the peephole sequence, `gen_peephole()` sets `pat = PATTERN(insn)` and calls `match_rtx()` on the corresponding MD pattern. `match_rtx()` emits specialized checks for captures (`MATCH_OPERAND`, `MATCH_OPERATOR`, `MATCH_PARALLEL`), duplicates (`MATCH_DUP`, `MATCH_PAR_DUP`, `MATCH_OP_DUP`), fixed codes, fixed modes, scalar/vector child counts, literal integer/string fields, and register numbers. Failures jump to a peephole-specific label.

If every insn pattern matches, the generated code evaluates the optional condition string from operand 1 of the peephole definition. On success, it rewrites `PATTERN(ins1)` as a synthetic `PARALLEL` of all captured operands so `insn-extract` can recover them later, stamps `INSN_CODE(ins1)` with the peephole code number, optionally deletes the remaining matched insns with `delete_for_peephole()`, and returns the next instruction after the matched range. If no generated clause matches, the final fallback returns `0`.

## Dependencies

- MD reader and generator scaffolding: `gensupport.h`
- RTL structure accessors and opcodes: `rtl.h`
- Diagnostic and setup support: `errors.h`, `bconfig.h`, `system.h`, `coretypes.h`, `tm.h`
- Generated output depends on backend runtime APIs such as `NEXT_INSN`, `NOTE_P`, `NONJUMP_INSN_P`, `PATTERN`, `LABEL_P`, `BARRIER_P`, `rtx_equal_p`, `gen_rtx_PARALLEL`, `gen_rtvec_v`, and `delete_for_peephole`
- Generated file includes `output.h`, `recog.h`, `tm-constrs.h`, `flags.h`, and other target headers needed by the emitted matcher code

## Integration points

- Consumes only legacy `DEFINE_PEEPHOLE` machine-description entries and emits the backend runtime implementation that applies them.
- Encodes matched operands into `peep_operand[]` and a synthetic `PARALLEL`, which is the contract used later by operand extraction logic.
- Stamps `INSN_CODE(ins1)` with the MD definition index so other generated recognizer/output machinery can treat the transformed instruction as a recognized pattern.
- Relies on reload-time invariants documented in comments, especially the note that `NEXT_INSN(insn)` is guaranteed nonzero at the successful return site.

## Risks

- This generator explicitly does not support subregs in legacy peepholes for `'p'` format fields and treats them as unreachable, so unsupported MD constructs fail hard.
- Matching is emitted as straight-line code with many gotos; incorrect path reconstruction or operand capture ordering would cause subtle miscompiles rather than isolated local failures.
- `max_opno` and `n_operands` are global mutable state during generation; misuse would size `peep_operand[]` incorrectly or leave captures uninitialized.
- The generated matcher skips notes and certain `USE`/`CLOBBER` insns while scanning forward. If target expectations diverge from that policy, peepholes may match different instruction windows than intended.
- Optional condition strings are injected directly into generated C, so malformed or stale target-side conditions become compile-time failures in the generated output.

## Test/build signals

- Generation succeeds only if `init_rtx_reader_args()` succeeds and `stdout` remains error-free; otherwise `main()` returns `FATAL_EXIT_CODE`.
- Unsupported or inconsistent MD constructs can trigger `gcc_unreachable()` in the generator or generate failing code in the produced matcher, making successful bootstrap/build of generated sources the primary validation signal.
- The emitted function structure provides visible markers for debugging target peepholes: per-peephole failure labels, explicit `INSN_CODE` assignment, and a final `return 0` fallback.
- The final generated declaration `rtx peep_operand[max_opno + 1]` is a structural signal that operand numbering across all peepholes was parsed consistently.
