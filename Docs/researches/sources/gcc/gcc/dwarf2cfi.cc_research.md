# Research: sources/gcc/gcc/dwarf2cfi.cc

## Purpose

`dwarf2cfi.cc` builds and emits DWARF2 Call Frame Information (CFI) for GCC-generated RTL. Its job is to derive canonical frame address state, saved-register locations, return-address state, and argument-size adjustments from frame-related RTL notes and instructions, represent that state as DWARF CFI rows, attach intermediate `NOTE_INSN_CFI` annotations to the instruction stream, and finally serialize those rows into each function's FDE or assembler `.cfi_*` directives.

## Important APIs and Data Structures

- `dw_cfi_row` is the core state snapshot for one abstract CFI table row. It carries:
  - `cfa` and optional `cfa_cfi` for simple vs expression-based CFA definitions.
  - `reg_save`, a vector indexed by unwind column describing saved-register rules.
  - `window_save` for SPARC `DW_CFA_GNU_window_save`.
  - `ra_state` for AArch64 return-address signing state toggles.
- `dw_trace_info` models a pseudo basic-block trace used after real CFG information is no longer available. It tracks:
  - `head`, `beg_row`, `end_row`.
  - `beg_true_args_size`/`end_true_args_size` and delayed EH-facing args-size state.
  - `cfa_store`, `cfa_temp`, and `regs_saved_in_regs`, which are auxiliary interpretation state needed while decoding frame-related RTL.
  - section-switch and args-size ambiguity flags.
- `reg_saved_in_data` records register-to-register saves so later instructions can canonicalize through temporary save registers.
- `queued_reg_save` batches save CFIs until an appropriate flush point to reduce unnecessary location advances.
- Global state:
  - `cie_cfi_vec`, `cie_cfi_row`, `cie_return_save` cache CIE-derived initial state.
  - `trace_info`, `trace_work_list`, `trace_index` implement the pseudo-CFG and worklist propagation.
  - `add_cfi_insn`, `add_cfi_vec`, `cur_trace`, `cur_row`, `cur_cfa` hold the current synthesis target.

Important entry points and helpers:

- `expand_builtin_dwarf_sp_column`, `expand_builtin_init_dwarf_reg_sizes`, `init_one_dwarf_reg_size` support builtins that initialize unwind register metadata.
- `new_cfi`, `new_cfi_row`, `copy_cfi_row`, `copy_cfa`, `update_row_reg_save` allocate and clone CFI state.
- `lookup_cfa_1`, `cfa_equal_p`, `cfi_equal_p`, `cfi_row_equal_p` are comparison/reconstruction helpers used during validation and row transitions.
- `def_cfa_0`, `def_cfa_1`, `reg_save`, `add_cfi_args_size`, `add_cfi_restore` construct concrete DWARF opcodes from abstract state changes.
- `dwarf2out_frame_debug_*` handlers interpret explicit REG_CFA_* notes.
- `dwarf2out_frame_debug_expr` is the large fallback state machine that interprets frame-related RTL patterns when explicit notes are absent.
- `create_pseudo_cfg`, `scan_trace`, `create_cfi_notes`, `connect_traces`, `add_cfis_to_fde` form the main pipeline from instruction stream to FDE data.
- `output_cfi`, `output_cfi_directive`, `output_cfa_loc`, `output_cfa_loc_raw` serialize CFI either as raw DWARF bytes or assembler directives.
- `dwarf2out_do_eh_frame`, `dwarf2out_do_frame`, `dwarf2out_do_cfi_asm` decide whether unwind info is needed and whether GAS directives are usable.
- `execute_dwarf2_frame` is the pass body, invoked by `pass_dwarf2_frame`.

## Control Flow

The file follows a staged pipeline.

1. CIE setup:
   - `execute_dwarf2_frame` initializes frame-pointer register mapping and lazily calls `create_cie_data`.
   - `create_cie_data` seeds the initial CFA as stack pointer plus incoming-frame offset, records the incoming return-address location via `initial_return_save`, and captures any special register-save indirection needed to describe the return column.

2. Pseudo-CFG construction:
   - `create_pseudo_cfg` scans the final RTL stream and splits it into traces at save points such as labels, prologue-end notes, epilogue-begin notes, barriers, and section switches.
   - It stores each trace in `trace_info` and indexes them by starting insn in `trace_index`.

3. Per-trace CFI synthesis:
   - `create_cfi_notes` starts with the entry trace, then processes additional traces discovered via edge propagation.
   - `scan_trace` walks instructions in a trace, updates current CFA and saved-register state, emits `NOTE_INSN_CFI` notes before or after relevant insns, and propagates row state across jump, call, EH, and fallthrough edges.
   - `scan_insn_after` handles frame-related effects and `REG_ARGS_SIZE`.
   - `dwarf2out_frame_debug` first prefers explicit `REG_CFA_*` notes, then falls back to `dwarf2out_frame_debug_expr`, which interprets RTL `SET`/`PARALLEL` patterns using the documented rule system in the source comments.
   - Register saves are queued through `queue_reg_save` and emitted later by `dwarf2out_flush_queued_reg_saves` to cluster CFIs and reduce advance opcodes.

4. Cross-trace repair:
   - `connect_traces` compares the ending row of one trace with the beginning row of the next.
   - If rows already match, nothing is inserted.
   - If a trace begins with the same state as the previous trace began, it uses `DW_CFA_remember_state` / `DW_CFA_restore_state` and, if required by the target unwinder, a separate CFA restore.
   - Otherwise it emits a row delta via `change_cfi_row`.
   - EH-related delayed `args_size` adjustments are also patched here.

5. FDE assembly:
   - `add_cfis_to_fde` walks emitted `NOTE_INSN_CFI` notes, optionally creates labels and `DW_CFA_advance_loc4` markers when assembler-driven CFI still needs explicit location materialization, and appends final CFIs to the function FDE.

6. Final emission:
   - Later consumers call `output_cfi` for raw DWARF emission or `dwarf2out_emit_cfi` / `output_cfi_directive` for `.cfi_*` assembler directives.
   - `output_cfi` maps internal opcodes and operands onto `dw2_asm_output_*` primitives from `dwarf2asm.h`.

## Dependencies

- GCC RTL and pass infrastructure: `rtl.h`, `emit-rtl.h`, `function.h`, `tree-pass.h`, `cfgbuild.h`.
- DWARF support layers: `dwarf2out.h`, `dwarf2asm.h`, debug/unwind configuration from `debug.h`.
- Target hooks and machine description interfaces: `target.h`, `tm_p.h`, `common/common-target.h`.
- Exception and EH metadata: `except.h`, `get_eh_landing_pad_from_rtx`, nonlocal-goto labels.
- Output layer: `output.h` for `asm_out_file`.
- Numerous target macros and hooks such as `DWARF_FRAME_REGNUM`, `DWARF2_FRAME_REG_OUT`, `INCOMING_RETURN_ADDR_RTX`, `targetm.dwarf_register_span`, `targetm.output_cfi_directive`, `ASM_PREFERRED_EH_DATA_FORMAT`, and `HAVE_GAS_CFI_*`.

The file also depends on GC allocation (`ggc_alloc`, `ggc_cleared_alloc`) and GCC vector/hash abstractions.

## Integration Points

- Invoked as the RTL pass `pass_dwarf2_frame`, gated by `dwarf2out_do_frame()` and `targetm.have_prologue()`.
- Produces `NOTE_INSN_CFI` and `NOTE_INSN_CFI_LABEL` annotations in the RTL stream, which are later consumed during final assembly output.
- Populates `cfun->fde->dw_fde_cfi` and related FDE metadata for `.eh_frame`/`.debug_frame`.
- Consumes backend-emitted REG_CFA notes when available; otherwise interprets backend frame-related RTL directly.
- Interacts with target unwind policy through return-column mapping, stack realignment handling, signed offset choice, and custom directive emission.
- Supports debug consumers indirectly by forcing enough CFI/location information even when only debug info, not unwind tables, is requested.

## Risks

- The fallback interpreter in `dwarf2out_frame_debug_expr` is intentionally heuristic and comment-documented as fragile. It reconstructs meaning from RTL patterns after CFG lowering, so unusual backend frame sequences can misdescribe unwind state.
- Pseudo-CFG propagation assumes all incoming states to a trace match; mismatches become checking failures and indicate optimizer/backend inconsistencies.
- Several code paths assume simple register spans or constant offsets. Polynomial offsets and multi-register spans fall back to expression CFIs or limited supported forms.
- Stack realignment, delayed queue flushing, annulled branches, delay slots, EH edges, and section switches each have specialized handling; regressions there would likely appear as subtle unwinder failures rather than obvious compiler crashes.
- `args_size` tracking is explicitly approximate outside throw-capable points and uses delayed patch-up logic, so maintenance changes can easily break EH correctness.
- The file caches decisions such as `saved_do_cfi_asm` and CIE state globally across functions/TUs, which is efficient but raises coupling to target invariants and PCH behavior.

## Test/Build Signals

- Compile-time signals:
  - Heavy use of `gcc_assert`, `gcc_unreachable`, and `CHECKING_P` validation catches inconsistent CFA propagation, unsupported spans, and malformed frame-related RTL during checking builds.
  - The pass only runs when prologue generation and DWARF frame generation are both enabled, so successful builds under those configurations are a basic health signal.
- Structural runtime signals:
  - `dump_file` logging paths provide trace-by-trace diagnostics for row propagation and inserted fixups.
  - `debug_cfi_row` can dump synthesized row state via directive-like formatting.
- Output signals:
  - Correct generation of `NOTE_INSN_CFI`, `NOTE_INSN_CFI_LABEL`, `.cfi_*` directives, and populated `dw_fde_cfi` vectors indicates the pass completed its pipeline.
  - `dwarf2out_do_cfi_asm()` checks assembler capability before choosing directive emission, guarding unsupported EH encodings or missing GAS features.
- Practical verification implication:
  - Real confidence depends on successful assembly plus downstream unwinder/debugger behavior, especially on targets with register windows, return-address signing, multi-register spans, dynamic realignment, or delay-slot control flow.
