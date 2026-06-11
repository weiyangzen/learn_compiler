## `sources/binutils-gdb/sim/rx/reg.c`
Purpose: central RX simulator register/flag model, plus trace-friendly formatting and stack/heap collision tracking.

Important symbols/configuration:
- Global simulator knobs: `verbose`, `trace`, `enable_counting`, `rx_in_gdb`.
- Architectural state: global `regs` (`regs_type` from `cpu.h`), `step_result`, `heapbottom`, `heaptop`.
- Register metadata: `reg_names[]`, size helpers `b2mask[]`, `b2signbit[]`, signed bounds tables.
- Accessors/mutators: `get_reg`, `put_reg`, `get_reg64`, `put_reg64`.
- Flag helpers: `condition_true`, `set_flags`, `set_oszc`, `set_szc`, `set_osz`, `set_sz`, `set_zc`, `set_c`.
- Trace/state diff helpers: `trace_register_changes`, `psw2str`, `fpsw2str`.

Dependencies:
- `cpu.h` for register layout/enums/macros like `FLAGBIT_*`, `FLAG_*`, register IDs.
- `trace.h` for source-location lookup during stack/heap collision reporting.
- `bfd.h`/`defs.h` for shared simulator/platform types.

Integration role:
- `rx.c` relies on this file for all architectural register access and condition/flag evaluation.
- Stack pointer is virtualized through register id `0`, switching between `USP` and `ISP` based on `FLAGBIT_U`.
- Trace output here is the main low-level visibility layer for stepping/debugging.

Risks:
- Extensive global mutable state makes reentrancy/thread-safety unlikely.
- `put_reg` special-cases stack collision detection and exits the process on collision.
- `fpsw` write semantics are nontrivial and partly synthetic (`FSUM`), easy to break if modified casually.
- Invalid register IDs abort immediately.

Study notes:
- Read `put_reg` and `get_reg_i` first; they encode the simulator’s architectural register mapping.
- The flag setters are the contract used by arithmetic semantics in `rx.c`.
- `oldregs` is only for trace diffing, not architectural rollback.

## `sources/binutils-gdb/sim/rx/rx.c`
Purpose: main RX instruction decode/execute engine for the stand-alone simulator, including exceptions, cycle modeling, and optional profiling.

Important symbols/configuration:
- Optional profiling under `WITH_PROFILE`: opcode name tables, operand-type maps, per-op/per-pair counters, `pipeline_stats`.
- Optional timing under `CYCLE_ACCURATE`: cycle/stall tracking, register load latency (`RL`/`RLD`), branch alignment penalties.
- Decode cache/page state: `get_byte_base`, `decode_cache_base`, `get_byte_page`, `reset_decoder`, `maybe_get_mem_page`.
- Operand plumbing: `get_op`, `put_op`, macros `GD/GS/PD/...`.
- Control/exception path: `decode_jmp_buf`, `generate_exception`, `generate_access_exception`, `do_fp_exception`.
- Execution core: `decode_opcode` big switch over `RXO_*` IDs.

Dependencies:
- `opcode/rx.h` for decoded opcode structures and IDs.
- `cpu.h`, `mem.h`, `fpu.h`, `misc.h`, `err.h`, `syscalls.h`.
- `reg.c`-provided globals/helpers (`regs`, `get_reg`, `put_reg`, `set_flags`, `condition_true`, flag masks).

Integration role:
- This is the RX simulator’s core interpreter loop body.
- Couples decode cache + memory subsystem + register/flag model + syscall/exception behavior.
- Produces GDB-compatible stop codes via `RX_MAKE_*` macros and `longjmp`.

Risks:
- Heavy macro use hides side effects, especially `MATH_OP`, `FLOAT_OP`, `SHIFT_OP`, timing macros.
- Global state (`regs`, decode cache, timing globals) makes concurrent use unsafe.
- Some behavior intentionally reflects observed hardware over docs; comments note spec/chip mismatches.
- Special privilege and PSW update paths are scattered across opcode handlers and easy to regress.

Study notes:
- Start with `decode_opcode`, then trace helpers `get_op`/`put_op`.
- For timing questions, follow `CYCLE_ACCURATE` blocks and `regs.m2m`, `regs.rt`, `regs.fast_return`.
- Exception flow uses vector table reads from memory and falls back to host stop/exit behavior if vectors are uninstalled.

## `sources/binutils-gdb/sim/rx/syscalls.c`
Purpose: implements RX simulator host/syscall bridge, mostly for newlib-style semihosted calls via `int #255`.

Important symbols/configuration:
- Callback indirection: static `callbacks`, `set_callbacks`, `get_callbacks`.
- Argument decoding state: globals `argp`, `stackp`; `arg()` fetches from `R1..R4` then stack.
- Target memory marshaling: `read_target`, `write_target`.
- `rx_syscall(int id)` dispatches supported syscall IDs and writes return values into `R1`.

Dependencies:
- `sim/callback.h` host callback ABI.
- `cpu.h`/`mem.h` for registers and target memory access.
- `target-newlib-syscall.h` for syscall number constants.
- Uses `trace`, `verbose`, `heaptop`, `heapbottom`, `rx_cycles`, `mem_usage_cycles()` from elsewhere.

Integration role:
- Called from `RXO_int` handler in `rx.c` when interrupt vector `255` is used.
- Supports both callback-backed host I/O and direct host libc fallbacks for some operations.
- Maintains heap watermark state for stack/heap collision reporting in `reg.c`.

Risks:
- Fixed 256-byte transfer buffer truncates oversized `read`/`write` requests per call.
- Mixed use of raw numeric cases (`11`, `255`) and symbolic constants reduces clarity.
- Global `argp`/`stackp` makes nested/reentrant syscall dispatch unsafe.
- Host file access is intentionally exposed; behavior differs depending on `callbacks` presence.

Study notes:
- `open` is unusual: it skips to stack arguments because newlib’s variadic ABI leaves `r3/r4` unused here.
- `case 11` is effectively `sbrk` heap-top tracking, not a full allocator.
- `kill` treats pid `42` as the simulated process.

## `sources/binutils-gdb/sim/rx/syscalls.h`
Purpose: public interface for RX syscall callback plumbing and syscall dispatch.

Important symbols/configuration:
- Declares opaque `struct host_callback_struct`.
- Exports `set_callbacks`, `get_callbacks`, `rx_syscall`.

Dependencies:
- Consumed by `rx.c` and any simulator front-end configuring host callbacks.

Integration role:
- Small boundary header between RX execution core and syscall subsystem.

Risks:
- No include guard in the snippet.
- Interface exposes global singleton-style callback state rather than per-instance state.

Study notes:
- Minimal header; most behavior lives entirely in `syscalls.c`.

## `sources/binutils-gdb/sim/rx/trace.c`
Purpose: RX disassembly/source-tracing support, including symbol filtering, source line lookup, and formatted per-instruction display.

Important symbols/configuration:
- Disassembler memory hook: `sim_dis_read`.
- Symbol preprocessing: `remove_useless_symbols`, `compare_symbols`.
- Output buffering: static `opbuf`, `op_printf`, `op_styled_printf`.
- BFD/disassembly state: `current_bfd`, `symtab`, `code_section`, `code_base`, `info`.
- Source cache: linked-list `Files`, `load_file_and_line`.
- Public entry points: `sim_disasm_init`, `sim_get_current_source_location`, `sim_disasm_one`.

Dependencies:
- BFD + disassembler APIs: `bfd.h`, `dis-asm.h`.
- RX memory/register access via `mem.h`, `cpu.h`.
- `load.h` note ties into endianness handling.

Integration role:
- Supplies source/line data to tracing and to stack-collision diagnostics in `reg.c`.
- `sim_disasm_one` prints mixed source/function/disassembly trace during stepping.

Risks:
- Uses `vsprintf` into a fixed-size static buffer; overflow potential if disassembler output grows unexpectedly.
- Static global state means no multi-instance isolation.
- `load_file_and_line` does path fallback by stripping leading components; helpful but potentially ambiguous.

Study notes:
- The endianness XOR-by-3 logic matches RX simulator memory layout assumptions elsewhere.
- `sim_get_current_source_location` lazily initializes BFD/disassembler state on first use.

## `sources/binutils-gdb/sim/rx/trace.h`
Purpose: interface for RX disassembly/source-trace services.

Important symbols/configuration:
- `sim_disasm_init`
- `sim_disasm_one`
- `sim_get_current_source_location`

Dependencies:
- Requires `bfd *` type from includers.

Integration role:
- Used by RX front-end/core code to enable human-readable stepping and source correlation.

Risks:
- No include guard in the snippet.
- Exposes BFD-specific API directly.

Study notes:
- Thin declaration header; semantics are in `trace.c`.

## `sources/binutils-gdb/sim/sh/gencode.c`
Purpose: build-time generator for SH simulator decode tables, generated interpreter fragments, and opcode metadata.

Important symbols/configuration:
- Core opcode schema: `op` struct with `defs`, `refs`, mnemonic `name`, bit-pattern `code`, emitted semantic lines `stuff[]`.
- Large opcode inventories: `tab[]`, `movsxy_tab[]`, `ppi_tab[]`.
- Generation modes via CLI:
  - `-t`: pretty opcode table
  - `-d`: opcode `#define`s
  - `-s`: decode tables
  - `-x`: simulator `switch` body (`code.c`)
  - `-p`: PPI interpreter (`ppi.c`)
- Expansion/generation helpers: `expand_opcode`, `filltable`, `gensim_caselist`, `ppi_filltable`, `ppi_gensim`, `dumptable`.

Dependencies:
- Standard C + `libiberty.h`.
- Consumed by build rules in `sim/sh/local.mk`; generated outputs are included into `interp.c`.

Integration role:
- Encodes SH ISA semantics declaratively and emits the interpreter artifacts used at runtime.
- Bridges assembler-style opcode patterns to dense jump tables and switch-case bodies.

Risks:
- Generator correctness is critical; bugs silently become large-scale simulator decode bugs.
- Pattern language is custom and compact; hard to modify safely without understanding all wildcard forms.
- Many emitted semantic snippets are string fragments, so compile-time checking only happens after generation.

Study notes:
- `tab[]` is the main ISA description; study a few entries plus `gensim_caselist` to see how patterns become executable code.
- Conflict reporting exists (`-w`) and is useful when changing opcode patterns.
- `sorttab` stabilizes ordering so later, more-specific entries can override earlier generic ones.

## `sources/binutils-gdb/sim/sh/interp.c`
Purpose: main SH simulator runtime: memory model, trap/syscall emulation, generated instruction execution, profiling, GDB register access, and simulator lifecycle hooks.

Important symbols/configuration:
- Global architectural/runtime state: `saved_state`.
- Generated decode artifacts: `sh_jump_table`, `sh_dsp_table`, `ppi_table`, plus included `ppi.c` and `code.c`.
- Register/status macros for SH core, banked registers, DSP/FP state, and memory access.
- Memory and exception helpers: fast read/write paths, special-address handling, bus-error logic.
- Runtime engine: `sim_resume`.
- GDB integration: `sh_reg_store`, `sh_reg_fetch`, `sim_stop_reason`, `sh_pc_get/set`.
- Simulator lifecycle/config: `sim_open`, `sim_create_inferior`, `sim_do_command`, `sim_read`, `sim_write`, `sim_info`.
- DSP/loop helpers: `init_dsp`, `get_loop_bounds`, `get_loop_bounds_ext`, `do_long_move_insn`, `do_blog_insn`.

Dependencies:
- GNU sim framework headers (`sim/callback.h`, `sim/sim.h`, `sim-base.h`, `sim-options.h`, etc.).
- BFD for machine selection/start address.
- Generated `code.c`/`ppi.c`/tables from `gencode.c`.
- `sh-sim.h` for `saved_state_type`.

Integration role:
- This is the SH simulator proper: it owns execution, memory, host interfacing, profiling, and debugger-facing register transport.
- Uses generated code as an embedded interpreter backend while keeping platform/runtime concerns in handwritten C.

Risks:
- Very macro-heavy and stateful; control flow uses `goto top`, delay-slot state, and included generated code.
- Global singleton `saved_state` means non-reentrant design.
- Several “special address” and endian conversions are subtle; mistakes can corrupt IO/DSP behavior.
- Trap/syscall emulation mixes host calls, byte swapping, and target ABI assumptions.

Study notes:
- Read in layers: `saved_state`/macros, memory helpers, `trap`, DSP helpers, then `sim_resume`.
- `sim_resume` is the execution loop, but much opcode logic lives in generated `code.c`.
- `init_dsp` dynamically swaps opcode tables depending on `bfd_mach`, so architecture selection affects decode tables at runtime.

## `sources/binutils-gdb/sim/sh/local.mk`
Purpose: Automake fragment defining how the SH simulator library, runner, and generated sources are built.

Important symbols/configuration:
- Builds `libsim.a` from `interp.o`, generated/common device objects, and `table.o`.
- Declares generated outputs: `gencode`, `code.c`, `ppi.c`, `table.c`.
- Custom build-time toolchain rules for `gencode$(EXEEXT)` using `*_FOR_BUILD`.
- Generation rules:
  - `gencode -x > code.c`
  - `gencode -p > ppi.c`
  - `gencode -s > table.c`

Dependencies:
- Relies on common simulator make variables (`SIM_NEW_COMMON_OBJS`, `SIM_HW_DEVICES`, `SIM_COMMON_LIBS`).
- Consumes `gencode.c` as a build-time generator.

Integration role:
- Ensures generated interpreter fragments exist before `modules.c` scanning and final SH simulator build.

Risks:
- Generated `.c` files are included rather than compiled standalone; dependency mistakes can create stale interpreter code.
- Cross-build correctness depends on using the build machine compiler for `gencode`.

Study notes:
- This file explains why `interp.c` includes `code.c`/`ppi.c` and where `table.c` comes from.

## `sources/binutils-gdb/sim/sh/sh-sim.h`
Purpose: SH simulator state layout definition, centered on `saved_state_type`.

Important symbols/configuration:
- `regstacktype` for SH2A register-bank snapshots.
- `saved_state_type` union:
  - `asregs` structured architectural/runtime state.
  - `asints[40]` alternate flat integer view.
- `asregs` includes:
  - GPRs + `pc`
  - FP/system-register unions
  - control-register union
  - execution bookkeeping (`ticks`, `stalls`, `cycles`, `exception`, etc.)
  - memory/profiling/DSP memory pointers
  - machine type and register-bank storage
- Profiling constants: `PROFILE_FREQ`, `PROFILE_SHIFT`.

Dependencies:
- Used heavily by `interp.c`.

Integration role:
- Defines the ABI of simulator runtime state shared across execution, debugger access, profiling, and DSP support.

Risks:
- Dense unions/overlays make layout-sensitive assumptions easy to break.
- Header comment says “Moxie Simulator definition”, clearly stale and misleading.
- State packs both architectural and host runtime fields, so accidental zeroing/copying has broad effects.

Study notes:
- Understanding `saved_state_type` is prerequisite for reading `interp.c`.
- The unioned FP/system/control register layout is intentionally alias-heavy.

## `sources/binutils-gdb/sim/sh/sim-main.h`
Purpose: tiny SH simulator umbrella header pulling in core simulator base types.

Important symbols/configuration:
- Includes `sim-basics.h` and `sim-base.h`.

Dependencies:
- Consumed by `interp.c`.

Integration role:
- Simplifies shared inclusion of common sim framework declarations.

Risks:
- Header comment is stale (“Moxie”, “This file is part of GDB”) and not SH-specific.

Study notes:
- No SH-specific logic here.

## `sources/binutils-gdb/sim/testsuite/aarch64/adds.s`
Purpose: AArch64 simulator test for `adds`/`subs` flag behavior in 32-bit and 64-bit forms.

Important symbols/configuration:
- Uses `testutils.inc` harness with `start`, `pass`, `fail`.
- Exercises Z/N/C/V outcomes with carefully chosen operands, including min-int overflow cases.

Dependencies:
- Requires assembler support for immediates like `#0x80000000`/`#0x8000000000000000`.
- Depends on branch-on-condition correctness (`bne`, `bpl`, `bcc`, `bvc`, `bcs`).

Integration role:
- Regression test for integer ALU + condition flags in the AArch64 simulator/tests framework.

Risks:
- Assumes assembler accepts these literal forms directly.
- Only spot-checks representative cases, not exhaustive flag-state combinations.

Study notes:
- Comments explain the intended flag each operand pair is validating.

## `sources/binutils-gdb/sim/testsuite/aarch64/addv.s`
Purpose: tests AArch64 NEON `addv` horizontal-add across lanes for byte/halfword/word element sizes.

Important symbols/configuration:
- Static vector input data in `.data`.
- Verifies result by moving scalar from vector lane and comparing against precalculated sums.

Dependencies:
- Requires correct `adrp` + `#:lo12:` addressing, `ldr q0`, and lane extraction `mov x1, v1.d[0]`.

Integration role:
- Validates vector reduction semantics in the AArch64 simulator.

Risks:
- Only checks a single dataset; errors that preserve these totals could slip through.
- Mixes 8B/16B, 4H/8H, 4S cases but no signedness edge cases.

Study notes:
- Good quick check for whether horizontal reduction writes only the destination scalar lane as expected.

## `sources/binutils-gdb/sim/testsuite/aarch64/bit.s`
Purpose: tests AArch64 vector bitwise select/manipulation ops `bif`, `bit`, `bsl`, and `eor`.

Important symbols/configuration:
- Three static vectors: `inputa`, `inputb`, `mask`.
- Uses `addv` after each transform to compress vector result into a simple scalar oracle.

Dependencies:
- Depends on correct semantics for vector-lane widths `.8b` and `.16b`.

Integration role:
- Regression coverage for NEON per-bit selection logic.

Risks:
- Sum-based oracle is compact but can miss some bit-placement bugs if totals collide.
- No direct lane-by-lane verification.

Study notes:
- `bif`, `bit`, and `bsl` are easy to confuse; this test distinguishes them by expected totals.

## `sources/binutils-gdb/sim/testsuite/aarch64/cmtst.s`
Purpose: tests AArch64 vector `cmtst` across byte, halfword, word, and doubleword element widths.

Important symbols/configuration:
- Builds comparison pairs with `rev64` and lane shuffles.
- Checks both full-mask results (`-1`/`0`) and horizontal sums of all-ones/all-zeros lane outputs.

Dependencies:
- Requires correct compare-mask materialization and vector lane reinterpretation.

Integration role:
- Covers vector compare-on-common-set-bits semantics, including varying element widths.

Risks:
- As with other vector tests, aggregate sums are lossy as an oracle.
- Uses manually constructed expectations that are less self-explanatory than scalar flag tests.

Study notes:
- The `.2d` case explicitly checks per-lane all-ones vs zero rather than only using `addv`.

## `sources/binutils-gdb/sim/testsuite/aarch64/cnt.s`
Purpose: tests AArch64 NEON `cnt` popcount per byte.

Important symbols/configuration:
- One 128-bit input vector.
- Uses `addv` to verify total bit counts for `.8b` and `.16b` interpretations.

Dependencies:
- Requires correct per-byte popcount and lane count handling.

Integration role:
- Simple regression for vector population-count implementation.

Risks:
- Aggregate-only check may miss lane-order bugs.
- Only one dataset.

Study notes:
- Fast sanity test for NEON integer data-path correctness.

## `sources/binutils-gdb/sim/testsuite/aarch64/fcmXX.s`
Purpose: tests scalar FP compare-with-zero instructions `fcmeq`, `fcmle`, `fcmlt`, `fcmge`, `fcmgt` for single and double precision.

Important symbols/configuration:
- Uses `fmov` to build `-1.0`, `0.0`, `1.0`.
- Reads boolean mask results from vector lanes and compares against `0` or `-1`.

Dependencies:
- Requires correct scalar-FP compare result encoding into SIMD register lanes.

Integration role:
- Covers FP compare-zero instruction family and result-mask conventions.

Risks:
- No NaN/infinity coverage.
- Only lane 0 is checked.

Study notes:
- Useful for distinguishing ordinary FP flags from compare-to-mask instructions that write vector results.

## `sources/binutils-gdb/sim/testsuite/aarch64/fcmp.s`
Purpose: tests scalar FP compare instructions (`fcmp`, `fcmpe`) against zero and against another register for both single and double precision.

Important symbols/configuration:
- Covers zero, positive, negative, `+Inf`, `-Inf`, and equal/ordered comparisons.
- Uses conditional branches (`bne`, `blo`, `bpl`) as the oracle on FP flags.

Dependencies:
- Requires correct exception-free infinity generation via division by zero in the simulator.
- Depends on floating-point condition-code mapping to integer branches.

Integration role:
- Core FP condition-flag regression for the AArch64 simulator.

Risks:
- Comment notes NaN cases are missing until exception support exists.
- Heavy reuse of branches means failures localize poorly without stepping.

Study notes:
- Good reference for expected ordered-compare behavior on infinities.

## `sources/binutils-gdb/sim/testsuite/aarch64/fcsel.s`
Purpose: tests AArch64 scalar FP conditional select `fcsel` for `eq`, `ne`, `lt`, `gt` in single and double precision.

Important symbols/configuration:
- Prepares source values `1.0`, `2.0`, `-1.0`.
- Uses preceding `fcmp` to establish flags, then verifies selected result with another compare.

Dependencies:
- Requires both FP compare flags and FP conditional-select datapath to be correct.

Integration role:
- Cross-checks flag production and FP conditional consumption.

Risks:
- Small case matrix; does not touch unordered conditions or NaNs.

Study notes:
- Compact end-to-end test for FP condition-code plumbing.

## `sources/binutils-gdb/sim/testsuite/aarch64/fcvtl.s`
Purpose: tests widening FP conversion instructions `fcvtl` and `fcvtl2` from `s` lanes to `d` lanes.

Important symbols/configuration:
- Data section stores raw IEEE-754 bit patterns for source floats and expected doubles.
- Verifies exact output bit patterns via lane extraction and integer compares.

Dependencies:
- Requires correct lane selection for lower vs upper halves and precise binary conversion.

Integration role:
- Regression for vector widening FP conversion.

Risks:
- Only four source values.
- Assumes exact bitwise results for representable inputs, which is appropriate here.

Study notes:
- Better oracle quality than sum-based vector tests because it checks exact IEEE encoding.

## `sources/binutils-gdb/sim/testsuite/aarch64/fcvtz.s`
Purpose: tests FP-to-integer conversions rounding toward zero: signed/unsigned, 32/64-bit, single/double inputs.

Important symbols/configuration:
- Stores raw float/double encodings for boundary-ish values: `-1.5`, max/min signed, max unsigned-representable patterns.
- Verifies results with integer compares for `fcvtzs` and `fcvtzu`.

Dependencies:
- Requires correct rounding-toward-zero and range-edge handling across widths.

Integration role:
- Important regression for FP conversion corner cases in the AArch64 simulator.

Risks:
- No explicit exception/invalid-conversion checks.
- Boundary constants rely on exact encoded inputs being what comments intend.

Study notes:
- This is one of the stronger AArch64 tests here because it covers multiple widths and signedness combinations.

## `sources/binutils-gdb/sim/testsuite/aarch64/fminnm.s`
Purpose: tests FP min/max-number instructions `fminnm` and `fmaxnm` for scalar single and double precision.

Important symbols/configuration:
- Covers ordinary numeric comparisons and infinities.
- Uses `fdiv` by zero to manufacture infinities.

Dependencies:
- Requires IEEE-ish infinity behavior and min/max-number semantics.

Integration role:
- Regression for FP min/max instructions distinct from plain compare/select flow.

Risks:
- Does not cover NaN-specific “number” behavior, which is the main semantic distinction of `*nm`.
- One double-precision check appears asymmetric (`fminnm d1, d0, d1` followed by `fcmp d0, d0`), so the oracle is weaker there.

Study notes:
- Worth pairing with implementation review because NaN behavior is not exercised.

## `sources/binutils-gdb/sim/testsuite/aarch64/fstur.s`
Purpose: tests unscaled-offset FP load/store instructions `ldur/stur` for scalar single/double and vector quad variants.

Important symbols/configuration:
- Uses offsets `#255` and `#-256` to exercise full signed immediate range edges.
- Copies loaded value into temporary storage and compares raw memory words.

Dependencies:
- Requires correct unscaled address calculation, sign-extended offsets, and full-width FP/vector memory transfer.

Integration role:
- Regression for FP/SIMD memory-access decoding and addressing.

Risks:
- Tests aligned accesses only.
- Memory-copy style oracle checks data preservation, not direct register bit patterns after load.

Study notes:
- Good address-generation test because it explicitly biases base registers before `ldur/stur`.

## `sources/binutils-gdb/sim/testsuite/aarch64/ldn_multiple.s`
Purpose: tests AArch64 structure load-multiple instructions `ld1`, `ld2`, `ld3`, `ld4` with several arrangement forms and post-index modes.

Important symbols/configuration:
- One 32-byte input buffer.
- Exercises:
  - no offset
  - post-index immediate
  - post-index register
- Uses `addv` totals from destination vectors as compact expected-value checks.

Dependencies:
- Requires correct deinterleaving/structure-load semantics and base-register updates.

Integration role:
- Broad vector memory-format regression for AArch64 SIMD loads.

Risks:
- Sum-based validation can hide lane-order defects.
- Does not directly assert updated base register values.

Study notes:
- Covers both arrangement width changes and structure count changes, which are common decode/execute bug areas.

## `sources/binutils-gdb/sim/testsuite/aarch64/ldn_single.s`
Purpose: tests AArch64 single-lane structure loads `ld1`/`ld2`/`ld3`/`ld4` into selected vector lanes with different post-index modes.

Important symbols/configuration:
- Builds vectors lane-by-lane using byte/halfword/word/double forms.
- Mixes immediate and register post-increment addressing.
- Validates via `addv` totals across destination vectors.

Dependencies:
- Requires correct lane insertion semantics, element-size scaling, and structure deinterleaving.

Integration role:
- Complements `ldn_multiple.s` by covering lane-targeted structure loads rather than whole-vector structure loads.

Risks:
- Again, aggregate sums are weaker than per-lane comparisons.
- Base-register update correctness is indirect, not explicitly checked.

Study notes:
- Useful when debugging lane index decode, especially mixed-size element insertion.
