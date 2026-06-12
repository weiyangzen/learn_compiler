# Research: sources/gcc/gcc/gentarget-def.cc

## Purpose

`gentarget-def.cc` generates `insn-target-def.h`, the auto-generated fragment that wires machine-description patterns named in `target-insns.def` into the `targetm` hook layer. It discovers available `define_insn` and `define_expand` forms, validates their operand prototypes, folds target conditions where possible, and emits `TARGET_HAVE_*`, `TARGET_GEN_*`, and `TARGET_CODE_FOR_*` macros plus helper functions.

## Important APIs/data structures

- `insn_hasher`: hashes RTL definitions by pattern name (`XSTR (x, 0)`), allowing fast lookup of `define_insn` / `define_expand` entries.
- Global tables:
  - `insns`: pattern-name to `rtx` map for available definitions
  - `stubs`: set of invalid-prototype stub suffixes already emitted
  - `have_funcs`: memoizes generated `target_have_*` wrappers for repeated C conditions
- `parse_argument`: parses prototype fragments like `x0` and `opt1`, returning operand index and whether the operand is required.
- `def_target_insn`: core emitter for one `DEF_TARGET_INSN` entry from `target-insns.def`.
- `add_insn`: records named `define_insn` / `define_expand` forms discovered by `read_md_rtx`.

## Control flow

1. `main` sets `progname`, initializes the machine-description reader via `init_rtx_reader_args`, and allocates the three hash tables.
2. It streams all processed MD definitions with `read_md_rtx`, recording only `DEFINE_INSN` and `DEFINE_EXPAND` through `add_insn`.
3. After ingestion, it emits the generated header prologue and an `insnify` helper that converts generic `rtx` output into `rtx_insn *` sequences.
4. Inclusion of `target-insns.def` expands `DEF_TARGET_INSN(INSN, ARGS)` into repeated calls to `def_target_insn`.
5. For each target insn declaration, `def_target_insn`:
   - parses and validates the C prototype
   - constructs a canonical stub suffix from argument types
   - looks up the machine-description implementation by name
   - validates actual operand counts via `get_pattern_stats`
   - folds or wraps the MD C condition with `maybe_eval_c_test`
   - emits either real generator/have/code macros or fallback invalid stubs and `CODE_FOR_nothing`
6. The program exits with `FATAL_EXIT_CODE` on parse errors, MD inconsistencies, stream flush errors, or prior diagnostics.

## Dependencies

- Machine-description support: `read-md.h`, `gensupport.h`
- RTL and target typing: `tm.h`, `rtl.h`, `coretypes.h`
- Diagnostics and process status: `errors.h`, `system.h`, `bconfig.h`
- GCC hash containers: `hash-table.h`
- Generated definition list: `target-insns.def`

## Integration points

- Consumes the processed MD stream produced by `gensupport`.
- Produces `insn-target-def.h`, which becomes part of backend target hook wiring.
- Reuses `maybe_eval_c_test` so generated `TARGET_HAVE_*` macros can collapse to constant true/false hooks when possible.
- Uses `get_file_location` and `get_pattern_stats` for precise diagnostics against the original `.md` sources.

## Risks

- Prototype validation is strict and order-sensitive. A mismatch between `target-insns.def` and the actual MD pattern shape will fail generation rather than degrade gracefully.
- The file assumes pattern names are unique among named `define_insn` and `define_expand` entries; duplicates are hard errors.
- If a target condition is not compile-time constant, the generated wrapper function becomes part of the backend ABI surface for that header output.
- Stub sharing by prototype suffix is efficient, but it means unrelated missing patterns with the same signature intentionally collapse to one `invalid_*` helper.

## Test/build signals

- Errors surface during generated-header rebuilds, not at compiler runtime.
- There are explicit fatal diagnostics for malformed prototypes, required-after-optional operands, duplicate MD names, and operand-count mismatches.
- Successful generation also depends on clean stdout write/flush/close behavior, so build-system piping failures are treated as hard errors.
