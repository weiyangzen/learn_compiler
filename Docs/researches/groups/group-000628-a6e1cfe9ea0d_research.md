## `sources/binutils-gdb/sim/m68hc11/interrupts.h`
- Purpose: declares the 68HC11/68HC12 interrupt model used by the simulator: interrupt IDs, pending-state bookkeeping, history, and the public interrupt-management API.
- Important symbols/configuration: `enum M6811_INT` defines vector/order indexes; `struct interrupt_def` maps hardware flag/enable bits to interrupt numbers; `struct interrupt` tracks raise cycle/count/stop mode; `struct interrupts` owns pending mask, vector base, priority order, stats, and a fixed `MAX_INT_HISTORY` ring.
- Dependencies/integration: depends on simulator core types like `SIM_DESC`, `sim_cpu`, `uint16_t`, `int64_t`; consumed by CPU code through `interrupts_initialize/reset/update_pending/process/raise/info`.
- Risks/study notes: `pending_mask` is `unsigned long`, so the enum size must stay within host word width; callers must refresh pending state whenever IO registers change; vector base and priority are runtime-configured, so correctness depends on register-side code updating this state consistently.

## `sources/binutils-gdb/sim/m68hc11/local.mk`
- Purpose: automake fragment for building the `sim/m68hc11` simulator library, run harness, and generated instruction-decoder sources.
- Important symbols/configuration: forces `WITH_TARGET_{WORD,CELL,ADDRESS}_BITSIZE=32` and `WITH_TARGET_WORD_MSB=31` to work around truncation in shared sim code during bank-switched addressing; build outputs include `gencode`, `m68hc11int.c`, `m68hc12int.c`.
- Dependencies/integration: links `interp.o`, generated decoder objects, `interrupts.o`, board/device objects, and common simulator objects into `%D%/libsim.a`; `modules.c` is generated after build outputs; `hw-config.h` is an object dependency barrier.
- Risks/study notes: the 32-bit-address override is ABI-relevant and explicitly compensates for a `sim-common` bug; generated decoder files are build-time critical; the custom `gencode` rules use build-host compiler variables, not target ones.

## `sources/binutils-gdb/sim/m68hc11/m68hc11-sim.h`
- Purpose: central CPU/model header for the 68HC11/68HC12 simulator, defining CPU state, register accessors, memory helpers, CCR update helpers, stack semantics, and execution support APIs.
- Important symbols/configuration: `struct m68hc11_sim_cpu` is the main per-CPU state; `enum cpu_type`, `enum M6811_Special`, register-number macros, IO mapping helpers, bank-switch fields (`bank_start/end/virtual/shift`), and many inline helpers (`memory_read*`, `cpu_fetch*`, push/pop, CCR updates).
- Dependencies/integration: pulls in simulator base headers, opcode definitions, signal/types headers, and `interrupts.h`; used by the interpreter and device code to access registers, mapped IO space, cycles, and stack conventions for both HC11 and HC12.
- Risks/study notes: duplicate include of `opcode/m68hc11.h` is harmless but noisy; stack helpers intentionally differ between HC11 and HC12 and are easy to misuse; `memory_read/write*` halt via `cpu_memory_exception` on short transfers; bank translation exists but raw memory helpers use 16-bit addresses directly, so study where `phys_to_virt` is actually applied.

## `sources/binutils-gdb/sim/m68hc11/m68hc11_sim.c`
- Purpose: implements CPU initialization/reset/restart, indexed-address decoding, data movement helpers, special-instruction behavior, single-step execution, memory fault handling, and CLI option handling for the 68HC11/68HC12 simulator.
- Important symbols/configuration: `cpu_options` exposes `--cpu-reset`, `--emulos`, `--cpu-config`, `--bootstrap`; `cpu_get_indexed_operand_addr` implements HC12 indexed modes; `cpu_move8/16`, `cpu_dbcc`, `cpu_exg`, `cpu_special`, and `cpu_single_step` are core execution helpers.
- Dependencies/integration: relies on `m68hc11-sim.h` inline helpers, generated interpreters via `cpu_interpretor`, interrupt subsystem calls, simulator halt APIs, and memory access helpers; `cpu_special` bridges decoded pseudo-ops to actual behavior.
- Risks/study notes: `cpu_return` is empty, so any intended frame bookkeeping is absent here; reset initializes some timer compare bytes but appears asymmetric (`TOC4_H` is not set while `TOC4_L` is), worth checking against hardware spec; `sim_memory_error` uses `vsprintf` into a fixed buffer; ELF-start mode changes `WAI`/illegal-op semantics into process exit behavior.

## `sources/binutils-gdb/sim/m68hc11/sim-main.h`
- Purpose: minimal simulator umbrella header for this target.
- Important symbols/configuration: only includes `sim-basics.h` and `sim-base.h`.
- Dependencies/integration: serves as the conventional shared include name expected by the simulator framework and local source files.
- Risks/study notes: no target-local state lives here; real model definitions are in `m68hc11-sim.h`.

## `sources/binutils-gdb/sim/mcore/interp.c`
- Purpose: full instruction interpreter, runtime setup, register access shims, syscall/trap glue, and inferior initialization for the Motorola MCore simulator.
- Important symbols/configuration: `step_once` is the decode/execute loop; `set_initial_gprs` establishes ABI-visible startup state; `handle_trap1`, `util`, and `process_stub` map monitor/syscall behavior; register macros alias active GPRs/control regs and carry-bit operations.
- Dependencies/integration: depends on `mcore-sim.h`, simulator core APIs (`sim_core_read/write_*`, event loop, module/state allocation), BFD start address, and callback syscall map `cb_mcore_syscall_map`; installs custom PC/register fetch/store hooks in `sim_open`.
- Risks/study notes: the interpreter is monolithic and macro-heavy, so correctness is tied to side effects on `pc`, `needfetch`, and carry macros; `LAST_VALID_CREG` comment says only `0..12` implemented but bounds check allows up to `31`; some behaviors are explicitly unimplemented or warning-only (`stop`, `wait`, `doze`, `printf`, `scanf`).

## `sources/binutils-gdb/sim/mcore/local.mk`
- Purpose: build rules for the MCore simulator static library and local `run` binary.
- Important symbols/configuration: library is composed from `interp.o`, common simulator objects, hardware device objects, and `sim-resume.o`; `modules.c` is generated/no-distributed.
- Dependencies/integration: standard sim build pattern, with `%D%/hw-config.h` as a prerequisite for objects and link inputs.
- Risks/study notes: no target-specific CPP overrides here, unlike m68hc11; the target depends on common sim infrastructure as-is.

## `sources/binutils-gdb/sim/mcore/mcore-sim.h`
- Purpose: defines the MCore architectural register layout and per-CPU state block stored in `CPU_ARCH_DATA`.
- Important symbols/configuration: `struct mcore_regset` fixes the GDB-visible register ordering (`gregs`, `alt_gregs`, `cregs`, `pc`); `NUM_MCORE_REGS` flattens this layout for register fetch/store; `struct mcore_sim_cpu` adds `active_gregs` plus cycle/instruction counters.
- Dependencies/integration: used by interpreter macros and by register accessor hooks installed during `sim_open`.
- Risks/study notes: comment says only control regs `0..12` are implemented, but the flattened array includes all 32; any change in struct ordering is ABI-sensitive relative to GDB register numbering.

## `sources/binutils-gdb/sim/mcore/sim-main.h`
- Purpose: minimal target wrapper header for MCore simulator sources.
- Important symbols/configuration: only includes common simulator base headers.
- Dependencies/integration: standard include point for local source files and generated/common code.
- Risks/study notes: no target state here; all meaningful architecture definitions are elsewhere.

## `sources/binutils-gdb/sim/microblaze/interp.c`
- Purpose: main execution loop, decode/dispatch glue, register access shims, simulator startup, and inferior creation for the MicroBlaze simulator.
- Important symbols/configuration: `sim_engine_run` fetches 32-bit instructions, uses `get_insn_microblaze` plus `microblaze.isa` action expansion, handles delay slots and special `HALT`/`brk`/syscall cases; `set_initial_gprs` resets architectural state and immediate-extension tracking.
- Dependencies/integration: depends on `microblaze-sim.h`, `microblaze.h`, `microblaze-dis.h`, simulator memory/syscall/event APIs, and BFD entrypoint handling; register/PC fetch-store hooks are installed in `sim_open`.
- Risks/study notes: cycle counters are accumulated after an infinite loop, so the bottom accounting block is unreachable as written; delay-slot execution is manually re-decoded and rejects branch/return-in-delay-slot at runtime; syscall handling is encoded through `brki` with `IMM == 8`.

## `sources/binutils-gdb/sim/microblaze/local.mk`
- Purpose: automake fragment for building the MicroBlaze simulator library and `run` helper.
- Important symbols/configuration: standard pattern: `interp.o` plus common simulator/device objects into `%D%/libsim.a`; generated `modules.c` remains local-only.
- Dependencies/integration: relies on common sim build machinery and generated `hw-config.h`.
- Risks/study notes: no target-specific build-time overrides are present, so architectural quirks must be handled entirely in source.

## `sources/binutils-gdb/sim/microblaze/microblaze-sim.h`
- Purpose: defines the MicroBlaze CPU state blob used by the simulator runtime.
- Important symbols/configuration: `struct microblaze_regset` contains 32 GPRs, two special registers (`pc`, `msr`), execution counters, and IMM-extension state (`imm_enable`, `imm_high`); `MICROBLAZE_SIM_CPU` casts `CPU_ARCH_DATA`.
- Dependencies/integration: paired with `microblaze.h` macros and the register fetch/store functions in `interp.c`.
- Risks/study notes: struct order is debugger-facing per comment, so layout changes are ABI-sensitive; only two special registers are modeled here.

## `sources/binutils-gdb/sim/microblaze/microblaze.h`
- Purpose: macro layer for field extraction, architectural register aliases, immediate decoding, carry handling, memory access, and common constants used by the MicroBlaze interpreter.
- Important symbols/configuration: `GET_RD/RA/RB`, `IMM` composition logic, `PC/MSR/SP/RETREG` aliases, `MEM_RD_*`/`MEM_WR_*`, carry helpers, delay-slot/branch markers, and constants like `MICROBLAZE_HALT_INST`.
- Dependencies/integration: depends on `opcodes/microblaze-opcm.h` masks and the `CPU` object shape from `microblaze-sim.h`; heavily used inside `interp.c` and likely ISA action expansions.
- Risks/study notes: `IMM` semantics depend on `imm_unsigned` and sticky `IMM_ENABLE`; many instruction handlers rely on these macros’ side effects, so debugging usually requires expanding macro logic mentally.

## `sources/binutils-gdb/sim/microblaze/sim-main.h`
- Purpose: minimal umbrella header for the MicroBlaze simulator.
- Important symbols/configuration: only imports `sim-basics.h` and `sim-base.h`.
- Dependencies/integration: conventional target-local `sim-main.h`.
- Risks/study notes: contains no target state or policy.

## `sources/binutils-gdb/sim/mips/acinclude.m4`
- Purpose: configure-time logic for selecting MIPS simulator subtarget flags, architectural bitsizes, FPU width, and instruction-engine generation mode (`SINGLE`, `M16`, `MULTI`).
- Important symbols/configuration: sets `SIM_MIPS_SUBTARGET`, `SIM_MIPS_BITSIZE`, `SIM_MIPS_FPU_BITSIZE`, `SIM_MIPS_GEN`, `SIM_MIPS_SINGLE_FLAGS`, `SIM_MIPS_M16_FLAGS`, and, for `MULTI`, generates `mips/multi-run.c` and `mips/multi-include.h` plus lists of generated sources/objects/configs.
- Dependencies/integration: tied to target triple matching and igen-generated engines; emitted variables feed make/configure logic and runtime dispatch among machine variants via BFD machine IDs and ELF flags.
- Risks/study notes: this file is ABI/build critical because it changes code generation and runtime engine selection; MULTI mode shell-generates C source during configure, so debugging build issues requires following the emitted artifacts, not just this macro file.

## `sources/binutils-gdb/sim/mips/cp1.c`
- Purpose: implements MIPS CP1 floating-point register access, FCSR/FCR handling, IEEE754 operation wrappers, conversions, paired-single/MIPS-3D helpers, and exception-status propagation.
- Important symbols/configuration: `value_fpr`/`store_fpr`, `value_fcr`/`store_fcr`, `update_fcsr`, `rounding_mode`, `denorm_mode`, arithmetic wrappers (`fp_add/sub/mul/div/...`), MAC/FMAC helpers, reciprocal/rsqrt helpers, comparisons, classification, and conversions.
- Dependencies/integration: depends on `sim-main.h`, CP1/FCSR macros from `cp1.h`, simulator FPU primitives (`sim_fpu_*`), and broader CPU state macros such as `FGR`, `FCSR`, `FPR_STATE`, `SignalException*`, `SizeFGR()`.
- Risks/study notes: register-format tracking is strict and can degrade state to `fmt_unknown` on mismatched access; 32-bit FGR mode rejects odd-register double/long access; many helpers update FCSR before/after result publication, so exception timing matters; this file is central for ISA-visible FP corner cases.

## `sources/binutils-gdb/sim/mips/cp1.h`
- Purpose: declares CP1/FCSR bit layout, helper macros for condition codes and rounding mode, and flag indices used by the MIPS FPU implementation.
- Important symbols/configuration: masks/shifts for `FCSR` fields, `SETFCC`/`GETFCC`, `GETFS`, exception bit indices (`IR`..`UO`), and rounding modes (`FP_RM_*`).
- Dependencies/integration: consumed by `cp1.c` and other MIPS simulator code that manipulates floating-point status/control.
- Risks/study notes: FCC bit numbering includes a hole, hidden behind `fcsr_FCC_bit`; any mismatch with architectural spec would corrupt condition-code behavior across compare instructions.

## `sources/binutils-gdb/sim/mips/dsp.c`
- Purpose: publishes register-number lookup tables for MIPS DSP accumulator low/high registers.
- Important symbols/configuration: `DSPLO_REGNUM[4]` and `DSPHI_REGNUM[4]` map accumulator indices to architectural register IDs like `AC0LOIDX`.
- Dependencies/integration: relies on `sim-main.h`-provided MIPS register definitions/macros; likely used by DSP ASE instruction semantics elsewhere.
- Risks/study notes: simple data-only file, but the table contents are ABI-visible to any code indexing DSP accumulators.

## `sources/binutils-gdb/sim/mips/dv-tx3904cpu.c`
- Purpose: virtual hardware device modeling TX3904 CPU-side external interrupt delivery.
- Important symbols/configuration: `struct tx3904cpu` tracks pending reset/NMI/level and a scheduled event; ports are `reset`, `nmi`, `level`; `deliver_tx3904cpu_interrupt` translates pending inputs into MIPS exception signals or deferred retry.
- Dependencies/integration: plugs into the simulator hardware framework (`hw-main.h`), uses `STATE_CPU(sd, 0)` and MIPS exception macros like `SignalExceptionInterrupt`.
- Risks/study notes: explicitly assumes a single processor (`CPU 0`); interrupt delivery is event-polled every cycle until mask conditions allow it, which is correct enough but inefficient; `level==0` is represented as `pending_level=-1` to clear CAUSE bits.

## `sources/binutils-gdb/sim/mips/dv-tx3904irc.c`
- Purpose: TX3904 interrupt-controller device model, including register bank, source-level configuration, and interrupt-priority output signaling.
- Important symbols/configuration: internal regs `ISR/IMR/ILR0..3`; ports for external/internal interrupt sources and output `ip`; `ILR_GET` extracts per-source priority; `tx3904irc_port_event` decides whether to emit CPU interrupt levels.
- Dependencies/integration: attaches MMIO region via `reg` property, uses simulator hardware/property APIs, byte-order helpers `H2T_4/T2H_4`, and emits output on `IP_PORT` for downstream CPU device consumption.
- Risks/study notes: comment states no support for multiple concurrent interrupts and edge-trigger assumptions for external sources; macro `NR_SOURCES` references `TMR3_PORT`, which is not defined in the visible enum, so this subset shows a probable compile-time bug or hidden mismatch.

## `sources/binutils-gdb/sim/mips/dv-tx3904sio.c`
- Purpose: TX3904 serial I/O device model with MMIO registers, software FIFOs, stdio/TCP backend I/O, interrupt generation, and periodic polling.
- Important symbols/configuration: register images `slcr/slsr/sdicr/sdisr/sfcr/sbgr`, FIFO helpers, `backend` property (`tcp` or `stdio`), `tx3904sio_tickle` for moving bytes and raising TX/RX interrupt flags, and `poll_event` for periodic backend polling.
- Dependencies/integration: attaches via `reg` property, uses `dv-sockser` for TCP backend, simulator stdio/poll APIs for console backend, and raises interrupt events on `INT_PORT`.
- Risks/study notes: FIFO growth is dynamic and unbounded; read/write register semantics are byte-lane-sensitive and endian-aware; DMA mode is explicitly unsupported and aborts if enabled; periodic polling stays active once started, so behavior depends on event-queue scheduling.

## `sources/binutils-gdb/sim/mips/dv-tx3904tmr.c`
- Purpose: TX3904 timer/counter device model with interval, pulse-generator, and watchdog modes, MMIO control registers, interrupt/flip-flop outputs, and event-driven ticking.
- Important symbols/configuration: `struct tx3904tmr` stores control/status registers, compare values, current counter `trr`, clock divisors, flip-flop state, and scheduled event; `deliver_tx3904tmr_tick` advances time and enforces per-mode behavior.
- Dependencies/integration: uses simulator hardware/property/event APIs, MMIO attach via `reg`, optional `clock` and `ext` properties, and emits `int` and `ff` port events.
- Risks/study notes: the device reschedules itself at `divisor*3/4`, intentionally oversampling relative to counter increments; timing correctness depends on `sim_events_time` and accumulated `roundoff_ticks`; comments note missing edge-sensitivity and imperfect mode fidelity, so this is functional rather than cycle-accurate.
