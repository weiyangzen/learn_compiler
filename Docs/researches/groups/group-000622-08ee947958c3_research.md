## `sources/binutils-gdb/sim/m32r/decodex.c`
Purpose: machine-generated decoder/extractor for the `m32rxf` simulator core. It maps raw instruction words to `M32RXF_INSN_TYPE`, binds them to runtime `IDESC` entries, and fills `ARGBUF` field unions for semantic execution.

Important symbols/configuration: `m32rxf_insn_data` is the static runtime descriptor table; `m32rxf_insn_sem[]` maps ISA instructions to semantic formats plus parallel/writeback pseudo-instructions; `init_idesc` links enum entries to `CGEN_INSN` metadata, attrs, length, and optional profiling timing. `m32rxf_decode` is a large switch-based classifier over 16-bit and 32-bit encodings, then jumps to `extract_sfmt_*` blocks that populate decoded operands and register pointers like `CPU (h_gr)[f_r1]`.

Dependencies: relies on CGEN-generated CPU description and helpers from `sim-main.h`, `cgen-mem.h`, `cgen-ops.h`, `sim-assert.h`; uses `CPU_CPU_DESC`, `CGEN_CPU_INSN_TABLE`, `CGEN_TRACE_EXTRACT`, `EXTRACT_MSB0_*`, `MODEL_TIMING`, and the `ARGBUF` layout defined elsewhere.

Integration role: this is the front door for m32rx instruction execution. `mloopx` feeds it raw fetched words, semantic fillers use the returned `IDESC`, and model/profiling hooks consume the extracted operand metadata and timing pointers. Parallel-capable instructions are wired through `par_idesc` chains to separate parallel and writeback pseudo-ops.

Risks: generated control flow is hard to audit manually; decode correctness depends entirely on CGEN inputs. The second writeback setup in `m32rxf_init_idesc_table` is guarded by `t->par_index != NOPAR` rather than `t->write_index != NOPAR`, which is only safe if both fields are always coupled in the generator. Several semantic formats reuse other field unions (`sfmt_or3` uses `sfmt_and3`, `sfmt_cmp` uses `sfmt_st_plus`), so structure compatibility is an implicit contract. Decoder matching mixes base-word dispatch with full-word mask tests; any generator drift here would misclassify instructions silently.

Study notes: focus first on `m32rxf_insn_sem[]`, then `m32rxf_decode`, then a few representative `extract_sfmt_*` handlers. The file shows the ISA split between 16-bit packed forms and 32-bit extended forms, plus how the simulator encodes register dependencies for profiling.

## `sources/binutils-gdb/sim/m32r/decodex.h`
Purpose: generated public decode header for the `m32rxf` core. It exposes decoder/init entry points and the enums that define instruction IDs and semantic format IDs.

Important symbols/configuration: `M32RXF_INSN_TYPE` enumerates both real instructions and simulator-only pseudo-instructions (`X_*`, `PAR_*`, `WRITE_*`); `M32RXF_SFMT_TYPE` enumerates argument layouts used by semantic handlers. Declares `m32rxf_decode`, `m32rxf_init_idesc_table`, and semantic-table initializers.

Dependencies: depends on shared simulator types like `SIM_CPU`, `IDESC`, `ARGBUF`, `CGEN_INSN_WORD`. Declares model callback signatures such as `m32rxf_model_m32rx_u_store/load/cti/mac/cmp/exec`, which connect decode/timing metadata to the profiling model.

Integration role: this is the type contract tying together generated decode, generated semantics/model code, and handwritten simulator support. Other m32rx files use its enums to index descriptor tables and reason about parallel/writeback variants.

Risks: enum ordering is ABI-like inside the simulator because tables index by these values; regenerated output must stay consistent with generated `semx-switch.c`/`modelx.c`. The long enum includes pseudo-instruction IDs intermixed with real opcodes, so code must not assume dense “real ISA only” ranges.

Study notes: the key thing to notice is that m32rx parallel execution is represented explicitly in the instruction enum, not as a runtime flag layered onto one opcode.

## `sources/binutils-gdb/sim/m32r/dv-m32r_cache.c`
Purpose: minimal hardware device model for cache-control MMIO registers relevant to simulator scache flushing.

Important symbols/configuration: `cris_io_write_buffer` handles writes to `MSPR_ADDR` and `MCCR_ADDR`; if purge bits (`MSPR_PURGE`, `MCCR_CP`) are set and `WITH_SCACHE` is enabled, it calls `scache_flush(sd)`. `attach_regs` requires a `"reg"` property and attaches the device into the parent bus address space. `dv_m32r_cache_descriptor` registers the device name `"m32r_cache"` and finish hook.

Dependencies: uses simulator/hardware framework APIs from `sim-main.h` and `hw-main.h`; address constants come from `dv-m32r_cache.h`. The device only has write-side behavior.

Integration role: this lets board/device configuration expose cache control addresses so guest code can invalidate simulator-side instruction/data cache overlays. `local.mk` includes it through `%C%_SIM_EXTRA_HW_DEVICES`.

Risks: function name `cris_io_write_buffer` looks copied from another target, which can mislead maintenance. The device state struct is empty, so all behavior is implicit. Reads and unsupported control bits are ignored. The `"reg"` property validation message says “three addr/size entries” although the code only fetches index `0`, suggesting stale/shared wording.

Study notes: this is a thin MMIO adapter, not a cache implementation. The interesting part is how device writes trigger simulator infrastructure (`scache_flush`) rather than emulating register state.

## `sources/binutils-gdb/sim/m32r/dv-m32r_cache.h`
Purpose: constants for the cache-control device model.

Important symbols/configuration: defines legacy/compatibility register addresses and bit masks: `MSPR_ADDR/MSPR_PURGE`, `MLCR_ADDR/MLCR_LM`, `MPMR_ADDR`, `MCCR_ADDR/MCCR_CP/MCCR_CM0/MCCR_CM1`. Comments explain that MSPR exists only for early chips but is retained for overlay compatibility.

Dependencies: consumed by `dv-m32r_cache.c`.

Integration role: provides the MMIO ABI surface the simulated firmware/OS uses to request cache purges or reference cache-control registers.

Risks: `MSPR_ADDR` and `MLCR_ADDR` are both `0xfffffff7`; comments imply different hardware meanings, but only purge behavior is implemented. Most bits are documented as unsupported, so guest software may observe incomplete device behavior.

Study notes: this header is effectively the device ABI spec for the simulator, and the comments are the only visible documentation of what is intentionally modeled versus stubbed.

## `sources/binutils-gdb/sim/m32r/dv-m32r_uart.c`
Purpose: UART hardware model that bridges guest MMIO reads/writes to either a socket-backed serial transport or host stdio fallback.

Important symbols/configuration: `m32r_uart_io_write_buffer` sends bytes written to `UART_OUTCHAR_ADDR`; if `dv_sockser_status(sd)` reports disconnected, it writes to simulator stdout, otherwise it uses `dv_sockser_write_buffer`. `m32r_uart_io_read_buffer` reads from `UART_INCHAR_ADDR` via `sim_io_poll_read` or `dv_sockser_read`, and synthesizes a two-byte status value at `UART_STATUS_ADDR` using `UART_INPUT_READY`/`UART_OUTPUT_READY` and optional `UART_INPUT_READY0` inversion. `dv_m32r_uart_descriptor` registers `"m32r_uart"`.

Dependencies: simulator core/hardware APIs plus `dv-sockser.h` for socket serial transport and `dv-m32r_uart.h` for register addresses/bit definitions.

Integration role: provides console/serial I/O for m32r board simulations. It attaches via the generic hardware tree and exposes board-specific UART registers.

Risks: the device state struct is empty, so there is no emulated FIFO or control state. Writes assume full success unless the socket layer returns `< 0`; partial writes are not represented. Reads ignore `nr_bytes` and often return fixed-size transfers (1 or 2 bytes). Status-register packing is slightly opaque because readiness polarity is compile-time configurable.

Study notes: the fallback policy matters: with no socket peer, guest UART I/O talks directly to host stdin/stdout, making this device part of the simulator UX as much as hardware emulation.

## `sources/binutils-gdb/sim/m32r/dv-m32r_uart.h`
Purpose: board-dependent UART MMIO constants and status-bit definitions.

Important symbols/configuration: compile-time address selection via `#ifdef M32R_EVA`; otherwise defaults to MSA2000 addresses. Exposes `UART_BASE_ADDR`, `UART_INCHAR_ADDR`, `UART_OUTCHAR_ADDR`, `UART_STATUS_ADDR`, and readiness bits `UART_INPUT_READY`/`UART_OUTPUT_READY`. `UART_INPUT_READY0` marks inverted input-ready polarity for EVA.

Dependencies: consumed by `dv-m32r_uart.c`.

Integration role: defines the guest-visible UART register map for the simulator’s serial device model.

Risks: board selection is compile-time only, and the comments admit these addresses should move into configuration rather than headers. EVA is marked “no longer supported” but still shapes code paths.

Study notes: the header reveals that the simulator currently hardcodes one board model’s UART layout instead of deriving it from a machine description.

## `sources/binutils-gdb/sim/m32r/local.mk`
Purpose: Automake fragment for building the m32r simulator, including generated CGEN outputs and device models.

Important symbols/configuration: `%C%_libsim_a_LIBADD` pulls in three CPU-family implementations (`m32r`, `m32rx`, `m32r2`) with their decode/model/main-loop objects. `%C%_SIM_EXTRA_HW_DEVICES = m32r_cache m32r_uart` ensures those devices are linked. `stamp-mloop*` rules invoke `$(CGEN_GEN_MLOOP)` with CPU-specific options; notably `m32rxf` and `m32r2f` use `-parallel-write` and separate semantic switch files. `cgen-cpu-decode*` rules generate `decode*.c/.h`, `model*.c`, and switch files with `with-scache with-profile=fn`.

Dependencies: integrates Automake variables, common simulator sources, CGEN generation scripts, and generated headers like `eng.h/engx.h/eng2.h`.

Integration role: this file is the build graph tying handwritten support code, generated decoder/model code, and device modules into `libsim.a` and the local `run` binary.

Risks: build correctness depends on CGEN regeneration discipline; stale generated files can desync from handwritten assumptions. The comments already flag `mono` usage as WIP. Three closely related CPU variants increase duplication and regeneration surface.

Study notes: this file is the quickest way to understand which sources are generated versus handwritten and which features differ by CPU family, especially parallel-write support for `m32rxf`/`m32r2f`.

## `sources/binutils-gdb/sim/m32r/m32r-sim.h`
Purpose: shared m32r simulator support header collecting register numbering, helper prototypes, profiling state, trap constants, and CPU-arch private data layout.

Important symbols/configuration: GDB register numbers (`PSW_REGNUM`, `PC_REGNUM`, `ACCL_REGNUM`, etc.), `m32r_decode_gdb_ctrl_regnum`, accessor macros `GET_H_CR/SET_H_CR`, `GET_H_PSW/SET_H_PSW`, `GET_H_ACCUM/SET_H_ACCUM`, profiling struct `M32R_MISC_PROFILE`, trap/exception addresses like `EIT_TRAP_BASE_ADDR` and `EIT_RESET_ADDR`, and `struct m32r_sim_cpu` with conditional `cpu_data` selected by `WANT_CPU_*`.

Dependencies: assumes CGEN-generated CPU data types (`M32RBF_CPU_DATA`, `M32RXF_CPU_DATA`, `M32R2F_CPU_DATA`) and many simulator macros/types from included headers. Uses `symcat.h` for token concatenation.

Integration role: this is the glue layer between handwritten support code and generated CPU-specific code. It normalizes common helper declarations across cores and exposes profiling/device/trap facilities used by the runtime and main loops.

Risks: the conditional layout of `struct m32r_sim_cpu` depends on `WANT_CPU_*`; comments explicitly warn this is bug-prone because different compilation units see different structure tails. The header also carries workaround prototypes because CGEN fails to emit some of them, so generator changes could break these assumptions.

Study notes: the most important architectural fact here is that the handwritten layer leans heavily on per-core compile-time specialization via `WANT_CPU`, not on one unified runtime-polymorphic CPU struct.

## `sources/binutils-gdb/sim/m32r/m32r.c`
Purpose: handwritten simulator support for the base `m32rbf` core: GDB register access, control-register semantics, accumulator access, and profiling/timing hooks.

Important symbols/configuration: `m32rbf_fetch_register`/`m32rbf_store_register` translate GDB register numbers to simulator state. `m32r_decode_gdb_ctrl_regnum` maps debugger control regs onto CGEN `H_CR_*` indices. `m32rbf_h_cr_get_handler`/`_set_handler` implement PSW/stack-mode behavior, including SP swapping between `SPI` and `SPU` when the mode bit changes. `m32rbf_h_accum_get_handler` sign-extends the top 24-bit accumulator representation into `DI`. Under `WITH_PROFILE_MODEL_P`, `m32rbf_model_insn_before/after` and `m32rbf_model_m32r_d_u_*` compute load and branch stalls.

Dependencies: depends on CGEN register accessors/macros from `sim-main.h`, `cgen-mem.h`, `cgen-ops.h`, plus shared declarations from `m32r-sim.h`.

Integration role: this is the base handwritten CPU behavior that other cores reuse for debugger register fetch/store and profiling scaffolding. It defines semantics for architectural state not cleanly handled by generated code alone.

Risks: `m32r_decode_gdb_ctrl_regnum` aborts on unknown control registers, so bad debugger input crashes the simulator. Register size is hardcoded to 4 bytes. Control-register handling for unknown slots `4` and `5` is admitted as unspecified. Profiling logic tracks loaded registers in a bitmask and assumes register numbers fit within that representation.

Study notes: this file is the best place to study non-generated architectural policy, especially PSW/stack-mode interactions and how cycle stalls are layered onto semantic execution.

## `sources/binutils-gdb/sim/m32r/m32r2.c`
Purpose: handwritten support for the `m32r2f` core, mostly mirroring base-core behavior while adding multi-accumulator helpers.

Important symbols/configuration: `m32r2f_fetch_register`/`store_register` delegate directly to `m32rbf_*`. Control-register and PSW handlers are duplicated from `m32r.c`. `m32r2f_h_accums_get_handler`/`_set_handler` add indexed accumulator access via `h_accums[1]` in addition to `h_accum`. Profiling hooks mostly delegate `before/after` to the base core, with core-specific `m32r2f_model_m32r2_u_*` callbacks.

Dependencies: same CGEN/runtime dependencies as `m32r.c`, plus shared declarations in `m32r-sim.h`.

Integration role: provides the per-core handwritten functions expected by generated m32r2 decode/model code, while minimizing duplication by reusing base fetch/store and profile entry/exit routines.

Risks: comments explicitly mark accumulator-index handling as a “quick hack”; only register `0` vs “else” is distinguished, so the visible code does not scale beyond two accumulators cleanly. The duplicated control-register code can drift from `m32r.c`. Profiling load/store handlers differ from base-core behavior: visible code does not call `check_load_stall` for load source regs or store source regs, so timing-model consistency across cores depends on external assumptions.

Study notes: compare this file side by side with `m32r.c` and `m32rx.c`; the differences are small but meaningful, especially around extra accumulators and profiling-model divergence.

## `sources/binutils-gdb/sim/m32r/m32rx.c`
Purpose: handwritten support for the `m32rxf` core, analogous to `m32r2.c`.

Important symbols/configuration: `m32rxf_fetch_register`/`store_register` reuse base-core implementations. `m32rxf_h_cr_get_handler`/`_set_handler` and PSW handlers duplicate base behavior. `m32rxf_h_accums_get_handler`/`_set_handler` expose dual-accumulator access. Profiling hooks provide `m32rxf_model_m32rx_u_*` callbacks required by generated `decodex`/`modelx` code.

Dependencies: shared simulator/CGEN headers and `m32r-sim.h`.

Integration role: this file fills the handwritten extension points for the m32rx generated pipeline: debugger register access, architectural special-register policy, and profiling model callbacks.

Risks: same duplication/drift risk as `m32r2.c`. Accumulator-index handling is again marked as a quick hack. Profiling load/store callbacks are lighter than base `m32r.c` equivalents and do not visibly model source-register load stalls for loads/stores, which may skew timing/profile behavior.

Study notes: this file matters because `decodex.h` declares the exact `m32rxf_model_m32rx_u_*` symbols consumed by generated timing tables; this is the handwritten half of that contract.

## `sources/binutils-gdb/sim/m32r/mloop.in`
Purpose: shell template that CGEN uses to generate the main execution loop for the base `m32r` core.

Important symbols/configuration: `extract16`/`extract32` call `@cpu@_decode` and `@cpu@_fill_argbuf`; `execute` wraps semantic dispatch, tracing, and profiling-model hooks. `xextract-simple`/`xextract-scache` fetch instructions and reject true parallel execution for base m32r. `xextract-pbb` compiles instruction blocks into scache entries, stopping at CTIs and using `SET_CTI_VPC`/`SET_INSN_COUNT`. A 32-bit instruction is identified by `(SI) insn < 0`.

Dependencies: instantiated by build rules in `local.mk`, includes generated `sem-switch.c` in exec variants, and depends on generated decode/fill_argbuf APIs.

Integration role: this template defines how fetched instruction words are grouped, decoded, traced, profiled, and handed to semantics for the non-parallel core.

Risks: instruction-width detection depends on sign bit conventions of the encoded word. Parallel handling is intentionally illegal except for parallel nops, and error signaling differs between simple extraction (`sim_engine_illegal_insn`) and PBB (`sim_engine_invalid_insn`). The template mixes simulator control flow with code-generation metasyntax, which makes debugging generated loops harder.

Study notes: this is the right file to understand the simulator’s “serial” fetch/decode/execute contract before reading the more complex parallel-capable `mloopx.in`/`mloop2.in`.

## `sources/binutils-gdb/sim/m32r/mloop2.in`
Purpose: main-loop template for `m32r2`, including support for paired parallel 16-bit instructions and explicit writeback pseudo-ops.

Important symbols/configuration: `emit_par_finish` emits writeback scache entries using `id1->par_idesc`; `emit_16` can substitute the parallel variant of an instruction; `emit_parallel` and `emit_full_parallel` compile both slots plus a finisher entry. The extractor handles misaligned single-step fetch, serial 32-bit instructions, serial 16-bit pairs, and parallel pairs. `trap || insn` is special-cased and serialized rather than treated as normal parallel execution. Full execution includes `sem2-switch.c`.

Dependencies: depends on generated decode/fill/emit helpers and semantic switch code produced by CGEN with `-parallel-write`.

Integration role: this is the block compiler/executor for the parallel-capable m32r2 core, converting fetched encodings into one or more scache entries that preserve pipeline/writeback behavior.

Risks: complexity is much higher than the base loop. Comments admit exception handling in parallel mode needs revisiting. Parallel compilation expands one architectural pair into multiple internal scache ops (3 fast or up to 6 full), so bugs in `par_idesc` chaining can corrupt writeback ordering. Special-case serialization of `trap || insn` is a visible architectural compromise.

Study notes: the key concept is that parallelism is not executed by a generic scheduler; instead, the compiler emits extra pseudo-instructions that stage execution and writeback explicitly.

## `sources/binutils-gdb/sim/m32r/mloopx.in`
Purpose: main-loop template for `m32rx`, structurally parallel to `mloop2.in`.

Important symbols/configuration: same core helpers as `mloop2.in`: `emit_par_finish`, `emit_16`, `emit_parallel`, `emit_full_parallel`, `emit_32`, and their traced/profiled variants. `xextract-pbb` handles misaligned fetch, 32-bit instructions, serial 16-bit pairs, true parallel pairs, and the `trap || insn` special case. Full execution includes `semx-switch.c`.

Dependencies: generated m32rx decode/emit helpers, generated `semx-switch.c`, and build-time `-parallel-write` support from `local.mk`.

Integration role: this is the execution/block-compilation template that makes m32rx’s parallel instruction model work with the generated decoder and semantic pseudo-instructions from `decodex.c`.

Risks: same multi-entry expansion and writeback-order risks as `mloop2.in`. Comments note deferred/unfinished handling around exceptions and potential optimization of trivial parallel cases like second-slot nop. The template assumes the second slot in a parallel pair is never a CTI, which is an architectural constraint that must match decode/ISA generation.

Study notes: read this together with `decodex.c` and `decodex.h`: `mloopx.in` explains why the decoder exposes `PAR_*` and `WRITE_*` pseudo-instruction IDs and how those extra descriptors are actually consumed.
