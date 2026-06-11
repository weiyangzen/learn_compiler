## `sources/binutils-gdb/sim/mn10300/interp.c`
- Purpose: main MN10300 simulator front-end. It opens/configures `SIM_DESC`, installs register/PC accessors, builds optional board-level memory/hardware topology, handles inferior creation, core fault signaling, software exceptions, and most FPU helper operations.
- Important symbols/config: global `struct _state State` is the architectural state store; `board` selects a board profile via `--board`; `sim_open` hardcodes little-endian defaults and base memory regions, and the `stdeval1` profile adds many `sim_hw_parse` devices plus MMIO regions. `sim_create_inferior` zeroes `State`, initializes `PC`, and sets `PSW_FE` for `bfd_mach_am33_2`.
- Dependencies: simulator framework (`sim_state_alloc`, `sim_cpu_alloc_all`, `sim_parse_args`, `sim_config`, `sim_engine_halt`), BFD entrypoint lookup, hardware parser/command layer, and `sim-fpu` helpers/macros from `mn10300-sim.h`.
- Integration role: this is the glue between generic sim infrastructure and MN10300-specific execution code generated elsewhere; it exposes core signal hooks and exception callbacks that generated engine/semantics code can rely on.
- Risks: `board` is global process state, not per-`SIM_DESC`; manual `zalloc`/`strcpy` handling never frees prior board strings; register fetch/store assumes 32-bit little-endian layout; `program_interrupt` mutates stack and PC through backdoor memory/register macros and uses a static recursion guard, so multi-CPU or reentrant behavior would be fragile.
- Study notes: the `stdeval1` block documents the simulated SoC wiring; the FPU helpers encode target-specific exception semantics around generic `sim_fpu` arithmetic and are central to FP behavior.

## `sources/binutils-gdb/sim/mn10300/local.mk`
- Purpose: Automake fragment for building the MN10300 simulator library and runner.
- Important symbols/config: `AM_CPPFLAGS_%C%` fixes poll interval and target word geometry; `%C%_SIM_EXTRA_HW_DEVICES = mn103cpu mn103int mn103tim mn103ser mn103iop`; `BUILT_SOURCES` and `%C%_BUILT_SRC_FROM_IGEN` enumerate generated decode/engine files.
- Dependencies: relies on common simulator objects, hardware device objects, and `IGEN` to generate `icache`, `idecode`, `semantics`, `model`, `support`, `itable`, `engine`, and `irun` from `mn10300.igen`, `am33*.igen`, and `mn10300.dc`.
- Integration role: defines the generated-code pipeline and the link composition that `interp.o`/`op_utils.o` plug into.
- Risks: build correctness depends on `stamp-igen` freshness and explicit dependency tracking; generated sources are not version-agnostic and must match the instruction description inputs.
- Study notes: this file is the quickest map of which MN10300 pieces are handwritten versus generated.

## `sources/binutils-gdb/sim/mn10300/mn10300-sim.h`
- Purpose: shared architectural header for MN10300 simulator code.
- Important symbols/config: defines `reg_t`, `dword`, `struct _state`, register indices (`REG_PC`, `REG_PSW`, `REG_FPCR`, etc.), PSW/FPCR bit masks, FPU register access macros, memory load/store macros, and exception hook macros embedded into `State`.
- Dependencies: assumes simulator globals/macros from `sim-base.h` and `sim-fpu.h`; depends on a compatibility global `simulator` for memory access macros.
- Integration role: canonical ABI between handwritten helpers and generated engine/semantics code; many macros directly alias `State.regs[]` slots.
- Risks: heavy macro use hides side effects and ties code to a single global simulator instance; comments note some compatibility debt; `struct fp_prec_t` is declared as an anonymous extern definition here, so consumers depend on exact matching in `interp.c`.
- Study notes: understanding register numbering and `FPCR`/`PSW` masks here is prerequisite for reading the generated instruction semantics.

## `sources/binutils-gdb/sim/mn10300/op_utils.c`
- Purpose: handwritten ALU/syscall helpers used by MN10300 instruction semantics.
- Important symbols/config: `genericAdd`, `genericSub`, `genericCmp`, `genericOr`, `genericXor`, `genericBtst` update `State.regs` and `PSW`; `do_syscall` marshals trap-0 arguments from registers/stack and routes to simulator syscall support.
- Dependencies: uses `mn10300-sim.h` register/memory macros, `sim-syscall` APIs, callback syscall translation, and halt signaling.
- Integration role: likely called from generated instruction handlers, either directly or via inlining through `sim-main.c`.
- Risks: arithmetic flag logic is handwritten and architecture-specific, so subtle carry/overflow bugs would surface here; syscall argument extraction is stack-layout dependent; `do_syscall` uses global `simulator` rather than the passed `sd` for halting and CPU lookup.
- Study notes: this file is the small, high-signal place to verify integer condition-code behavior without reading generated semantics.

## `sources/binutils-gdb/sim/mn10300/sim-main.c`
- Purpose: conditional inline inclusion shim.
- Important symbols/config: if `SIM_MAIN_INLINE` pulls this file through `sim-inline.c`, it includes `op_utils.c` under a `SIM_MAIN_C` guard.
- Dependencies: build-time inclusion model rather than normal compilation unit linkage.
- Integration role: allows helper functions to become inline-visible to generated simulator code for performance.
- Risks: including a `.c` file is intentionally nonstandard and can complicate debugging/symbol ownership if build flags differ.
- Study notes: this explains why `op_utils.c` exists both as source and as inlineable implementation payload.

## `sources/binutils-gdb/sim/mn10300/sim-main.h`
- Purpose: MN10300 simulator main include wrapper and hook definition point.
- Important symbols/config: disables `SIM_ENGINE_HALT_HOOK`; maps generic `SIM_CORE_SIGNAL` to `mn10300_core_signal`; conditionally includes `sim-fpu.h`, `sim-signal.h`, and `mn10300-sim.h` only when compiling generated support/semantics/decode/engine files.
- Dependencies: generic simulator basics/base headers plus the MN10300 core-signal function.
- Integration role: the generated code includes this header, so it is the bridge that injects MN10300-specific behavior into the common sim framework.
- Risks: conditional include behavior is compile-unit sensitive; missing or mismatched preprocessor symbols would change available declarations.
- Study notes: the comment documents a known igen limitation: target-specific headers are injected here instead of per-generated-file source templates.

## `sources/binutils-gdb/sim/moxie/interp.c`
- Purpose: full interpreter for the Moxie target, including instruction decode/execute loop, register accessors, simulator open/create logic, simple syscall handling, and optional DTB loading.
- Important symbols/config: global `cpu` union stores architectural state outside `SIM_CPU`; `sim_engine_run` decodes three instruction forms inline; `MOXIE_TRACE_INSN` emits register-rich traces; `load_dtb` writes a device tree blob at `0xE0000000`; `sim_open` sets big-endian mode and two memory regions.
- Dependencies: generic sim core memory APIs, `target-newlib-syscall.h`, `sim-io`, BFD entrypoint, and `moxie-sim.h` for per-CPU arch-data PC access.
- Integration role: unlike the generated MN10300 path, this is a self-contained handwritten interpreter that directly implements ISA semantics and startup ABI argument placement.
- Risks: state is split between global `cpu.asregs` and `CPU_ARCH_DATA`, with PC accessors using the latter while execution mostly uses the former; this dual-state model is easy to desynchronize. Several host interactions allocate buffers on demand for syscalls, and some error handling only comments “FIXME - set errno”.
- Study notes: the function bodies for `jsr/jsra/ret/swi` show the calling convention and simulator ABI most clearly; branch offsets and endianness helpers are worth checking first when debugging control-flow issues.

## `sources/binutils-gdb/sim/moxie/local.mk`
- Purpose: Automake fragment for the Moxie simulator and its bundled DTB asset.
- Important symbols/config: `AM_CPPFLAGS_%C%` bakes in `DTB="$(dtbdir)/moxie-gdb.dtb"`; `dtbdir = $(datadir)/gdb/dtb`; `dtb_DATA` installs the blob; the `moxie-gdb.dtb` rule rebuilds from DTS when `dtc` is available.
- Dependencies: common sim objects, `interp.o`, `sim-resume.o`, and external `dtc` for maintaining the blob.
- Integration role: couples the runtime’s `load_dtb` path with installed build artifacts.
- Risks: if `dtc` is absent, the source-tree DTB may stay stale; runtime behavior depends on the installed blob path matching the compile-time macro.
- Study notes: this file is the only visible evidence of how the Moxie simulator expects a device tree to enter the runtime.

## `sources/binutils-gdb/sim/moxie/moxie-sim.h`
- Purpose: minimal Moxie per-CPU architecture-data definition.
- Important symbols/config: `struct moxie_sim_cpu { unsigned_word registers[19]; }` and `PCIDX 17`; `MOXIE_SIM_CPU(cpu)` casts `CPU_ARCH_DATA`.
- Dependencies: generic `CPU_ARCH_DATA` ownership from simulator core.
- Integration role: provides the storage used by `moxie_pc_get`/`moxie_pc_set`, even though most execution state in `interp.c` lives in the separate global `cpu` union.
- Risks: visible register count (`19`) and `PCIDX` do not match the global interpreter’s `NUM_MOXIE_REGS`/`PC_REGNO` naming, reinforcing the dual-state maintenance hazard.
- Study notes: this header is tiny but important because it reveals the simulator core’s notion of Moxie register storage is not the same object the interpreter mostly mutates.

## `sources/binutils-gdb/sim/moxie/sim-main.h`
- Purpose: minimal Moxie simulator umbrella header.
- Important symbols/config: only includes `sim-basics.h` and `sim-base.h`.
- Dependencies: generic simulator framework only.
- Integration role: establishes the baseline include surface for Moxie sources; there are no target-specific hooks/macros here.
- Risks: none visible beyond being intentionally sparse.
- Study notes: contrast with MN10300 `sim-main.h`; Moxie does not use generated code hook injection here.

## `sources/binutils-gdb/sim/msp430/local.mk`
- Purpose: Automake fragment for the MSP430 simulator.
- Important symbols/config: links `msp430-sim.o` and `sim-resume.o` with common simulator and hardware-device objects; also overrides `modules.o` to ensure the target-local generated `modules.c` is used.
- Dependencies: no generated ISA pipeline is shown here; the simulator is built around the handwritten `msp430-sim.c`.
- Integration role: packages MSP430 runtime into `libsim.a` and a `run` helper binary.
- Risks: sparse build logic means more behavior is concentrated in the single large source file, which can make dependency boundaries less explicit.
- Study notes: useful mainly as confirmation that MSP430 execution is handwritten rather than igen/CGEN-generated in this subset.

## `sources/binutils-gdb/sim/msp430/msp430-sim.c`
- Purpose: full MSP430/MSP430X simulator runtime. It handles `SIM_DESC` setup, register access, inferior startup, opcode fetch/decode/execute, tracing, CIO emulation, syscall shims, memory operand semantics, and hardware multiplier/MMIO emulation.
- Important symbols/config: `msp430_reg_fetch/store` expose 16 architectural registers with 20-bit width handling; `sim_open` auto-creates default memory regions matching libgloss linker scripts; `msp430_step_once` is the core execution loop using `msp430_decode_opcode`; `get_op`/`put_op` implement operand addressing modes and special MMIO ranges; `maybe_perform_syscall` intercepts call targets `0x00160` and `0x00180..0x001BF`; `msp430_cio` handles TI CIO buffer protocol.
- Dependencies: `opcode/msp430-decode.h`, simulator trace/memory/syscall APIs, `msp430-sim.h` CPU/MMIO state, and BFD entrypoint loading.
- Integration role: this is the authoritative MSP430 ISA and ABI implementation in the visible subset, including target-specific debugger/test harness behaviors like `C$$IO$$`.
- Risks: large monolithic step function mixes decode, semantics, tracing, and host I/O; hardware multiplier side effects are embedded in generic memory reads/writes over magic address ranges; some faults call `fprintf`/`exit` directly instead of routing cleanly through simulator error APIs; 20-bit/16-bit address wrapping rules are subtle and explicitly special-cased.
- Study notes: read `get_op`/`put_op` first for addressing rules, then `do_flags`, then the `MSO_*` switch in `msp430_step_once`; that sequence explains most architectural behavior with the least context switching.

## `sources/binutils-gdb/sim/msp430/msp430-sim.h`
- Purpose: MSP430 per-CPU state definition plus hardware-multiply bookkeeping.
- Important symbols/config: `struct msp430_cpu_state` holds `regs[16]`, CIO hook addresses, 16x16 and 32x32 multiplier configuration/results, and `HWMULT(sd, field)` macro for convenient access.
- Dependencies: generic `CPU_ARCH_DATA` allocation by `sim_open`.
- Integration role: shared state contract used across register accessors, instruction execution, CIO handling, and synthetic MMIO multiplier emulation.
- Risks: integer field types are mixed signed/unsigned and host-width dependent in places (`int regs[16]`), so masking discipline in the `.c` file matters.
- Study notes: the enum pairs `hwmult_type`/`hw32mult_type` are the key to understanding the multiplier register emulation paths in `put_op`/`get_op`.

## `sources/binutils-gdb/sim/msp430/sim-main.h`
- Purpose: minimal umbrella header for MSP430 simulator sources.
- Important symbols/config: only includes `sim-basics.h` and `sim-base.h`.
- Dependencies: generic simulator framework.
- Integration role: provides common simulator types/macros to `msp430-sim.c`.
- Risks: none visible.
- Study notes: like Moxie, MSP430 does not need the extra generated-code hook machinery seen in MN10300.

## `sources/binutils-gdb/sim/or1k/arch.c`
- Purpose: machine-generated architecture registration table for the OR1K simulator.
- Important symbols/config: `or1k_sim_machs[]` lists available `SIM_MACH` implementations, conditionally including `or32_mach` and `or32nd_mach` behind `HAVE_CPU_OR1K32BF`.
- Dependencies: `sim-main.h`, `bfd.h`, and externally defined machine descriptors.
- Integration role: exposes which CPU/machine variants the OR1K simulator can instantiate.
- Risks: table contents are fully build-flag driven; visible duplication of the same preprocessor guard for both entries suggests variant availability is coupled rather than independently selectable here.
- Study notes: small but central for understanding target selection; behavior beyond registration is not in this subset.

## `sources/binutils-gdb/sim/or1k/arch.h`
- Purpose: machine-generated OR1K architecture constants/types header.
- Important symbols/config: fixes `TARGET_BIG_ENDIAN 1`; aliases machine word/address integral types (`WI`, `UWI`, `AI`, `IAI`); defines `MODEL_TYPE` (`MODEL_OR1200`, `MODEL_OR1200ND`) and `UNIT_TYPE` (`UNIT_NONE`, `UNIT_OR1200_U_EXEC`, `UNIT_OR1200ND_U_EXEC`).
- Dependencies: CGEN-generated type universe and whatever includes consume these enums/macros.
- Integration role: compile-time architecture metadata shared by generated OR1K simulator code.
- Risks: the hardcoded big-endian target assumption is ABI-significant; any mismatch with external tooling or machine descriptions would be structural, not incidental.
- Study notes: this header is mostly declarative, but it tells you the simulator model space and execution-unit taxonomy visible to generated OR1K code.
