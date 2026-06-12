# Research: sources/gcc/gcc/gencodes.cc

## Purpose
`gencodes.cc` scans the machine description and generates `insn-codes.h`, defining the `enum insn_code` members `CODE_FOR_<name>` for named `define_insn` and `define_expand` patterns.

## Important APIs/Data Structures
- `md_rtx_info`: machine-description record produced by the shared MD reader.
- `gen_insn(md_rtx_info *info)`: emits one enum member when the pattern has a usable name.
- Shared reader/runtime APIs from `gensupport.h`: `init_rtx_reader_args`, `read_md_rtx`, `maybe_eval_c_test`, `get_num_insn_codes`.
- Global control: `insn_elision = 0` disables dropping patterns so all code numbers remain visible.

## Control Flow
`main` sets `progname`, disables instruction elision, initializes the MD reader from CLI arguments, and prints the opening of `GCC_INSN_CODES_H` with `CODE_FOR_nothing = 0`. It then streams over all MD records. For `DEFINE_INSN` and `DEFINE_EXPAND`, `gen_insn` extracts the pattern name and condition string. Empty names and names beginning with `*` are skipped because they exist only for recognition. If `maybe_eval_c_test` proves the condition false, the generator emits `CODE_FOR_<name> = CODE_FOR_nothing`; otherwise it maps the symbol to `info->index`. At the end it writes `NUM_INSN_CODES = get_num_insn_codes ()` and checks stdout for failure.

## Dependencies
- Generator headers: `bconfig.h`, `system.h`, `coretypes.h`, `tm.h`, `rtl.h`, `errors.h`, `gensupport.h`.
- MD reader and RTL access macros: `GET_CODE`, `XSTR`.

## Integration Points
- Output becomes the canonical code-number enum used across instruction selection, emission, and recognition.
- Explicitly keeping elided patterns visible protects C/C++ code that may still refer to `CODE_FOR_*` names even when conditions fold false at build time.
- `CODE_FOR_nothing` provides a stable null-like value for unavailable instructions and for overloaded selection helpers generated elsewhere.

## Risks
- Condition evaluation depends on `maybe_eval_c_test`; if it cannot fully fold a condition, generated code numbers remain concrete rather than collapsing to `CODE_FOR_nothing`.
- Name filtering is syntax-based. A mistakenly starred or empty name disappears from the generated enum.
- Enum values depend on MD reader indexing, so upstream changes to pattern ordering affect generated numeric assignments.

## Test/Build Signals
- Build success requires `init_rtx_reader_args` to parse the MD input and stdout writes to succeed.
- Failure modes use `FATAL_EXIT_CODE`.
- The generated file should compile as a guarded header and expose `NUM_INSN_CODES` consistent with other MD-derived tables.
