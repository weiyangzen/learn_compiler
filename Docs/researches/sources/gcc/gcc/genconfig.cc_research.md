# Research: sources/gcc/gcc/genconfig.cc

## Purpose
`genconfig.cc` scans the machine description to derive configuration constants for recognition and expansion, emitting `insn-config.h` with operand-count limits, split/peephole limits, and feature flags such as `HAVE_peephole2`.

## Important APIs/Data Structures
- Global counters/flags:
  - `max_recog_operands`, `max_dup_operands`, `max_clobbers_per_insn`
  - `max_insns_per_split`, `max_insns_per_peep2`
  - `have_cmove_flag`, `have_cond_exec_flag`, `have_lo_sum_flag`, `have_rotate_flag`, `have_rotatert_flag`, `have_peephole_flag`, `have_peephole2_flag`
- `walk_insn_part(rtx, int recog_p, int non_pc_set_src)`: recursive RTL walker that updates counters and feature flags.
- Pattern-specific scanners: `gen_insn`, `gen_expand`, `gen_split`, `gen_peephole`, `gen_peephole2`.
- Shared MD-reader globals such as `register_filters`.

## Control Flow
`main` initializes the MD reader, prints the `GCC_INSN_CONFIG_H` preamble, seeds `max_recog_operands` to 29 so the final reported count is at least 30 for asm constructs, and streams over MD records. Each relevant pattern kind dispatches to a scanner that recursively walks the RTL pattern and updates maxima. `DEFINE_INSN` and `DEFINE_EXPAND` primarily affect operand, duplicate, and clobber counts; `DEFINE_SPLIT` updates split size; `DEFINE_PEEPHOLE2` additionally counts non-`MATCH_DUP`/`MATCH_SCRATCH` input insns to set `MAX_INSNS_PER_PEEP2`. After the scan, `main` writes all derived `#define`s and closes the header.

## Dependencies
- `bconfig.h`, `system.h`, `coretypes.h`, `tm.h`, `rtl.h`, `errors.h`, `gensupport.h`.
- MD reader accessors/macros: `GET_CODE`, `GET_RTX_FORMAT`, `GET_RTX_LENGTH`, `XEXP`, `XVECEXP`, `XVECLEN`, `XINT`.
- Shared MD-side structures like `register_filters`.

## Integration Points
- The generated `insn-config.h` is used by recognizers, emitters, and other generated code that need fixed-size arrays or feature gating.
- Feature flags such as `HAVE_peephole2` and numeric limits like `MAX_RECOG_OPERANDS` directly shape downstream generated code layouts.
- The file comments acknowledge that user code may override `MAX_INSNS_PER_SPLIT`, so the generator emits it behind `#ifndef`.

## Risks
- Many feature detections are pattern-shape heuristics living inside `walk_insn_part`; if RTL conventions evolve, flags may silently become stale.
- Fixed maxima are a long-standing compromise; the file itself notes the design should ideally avoid fixed upper bounds.
- Counters depend on walking selected RTL subtrees only; metadata outside those fields is ignored.
- `MAX_RECOG_OPERANDS` starts at 29 by policy, so the output may exceed the true MD maximum.

## Test/Build Signals
- Generator success depends on full MD scan and stdout write success.
- Output is a guarded header whose numeric values should agree with other generated files such as recognizer/extractor code.
- There is no self-test in the file; practical validation is successful downstream compilation of generated RTL support code.
