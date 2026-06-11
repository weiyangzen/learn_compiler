## `sources/binutils-gdb/sim/lm32/model.c`
Machine-generated LM32 CGEN model glue for simulator setup and optional profiling/timing. Almost every `model_lm32_*` handler ignores decoded fields and charges one `UNIT_LM32_U_EXEC` cycle via `lm32bf_model_lm32_u_exec`; `lm32_timing[]` maps each `LM32BF_INSN_*` enum to that unit/timing, so the visible model is effectively a uniform single-cycle profile. Non-profiling integration is in `lm32_model_init`, `lm32bf_prepare_run`, `lm32_init_cpu`, and `lm32_mach`, which wire register accessors, PC accessors, engine functions, IDATA lookup, and machine properties into libsim. Main risk/study note: because this file is generated and timing is flat, any LM32 pipeline/latency realism must come from CGEN inputs or other helpers, not hand-edits here.

## `sources/binutils-gdb/sim/lm32/sem-switch.c`
Machine-generated threaded/switch-dispatch execution core for LM32 semantics, used when labels/switch bodies are emitted instead of per-instruction function calls. The `DEFINE_LABELS` block preloads `CPU_IDESC(...).sem_fast_lab`/`sem_full_lab`, and `DEFINE_SWITCH` expands one big dispatcher with special virtual instructions (`X_*`) plus concrete instruction bodies using `ARGBUF`, `SEM_*` branch macros, `GETMEM*`/`SETMEM*`, and helpers like `lm32bf_divu_insn`, `lm32bf_break_insn`, `lm32bf_user_insn`. Integration role is hot-path execution, including SCACHE/PBB chaining (`WITH_SCACHE_PBB[_LM32BF]`) and `FAST_P` trace elision. Risks: generated duplication with `sem.c` means behavior changes must stay generator-driven; branch instructions also rely on `abuf->written` side bits for profiling/cache behavior, so subtle instrumentation bugs can hide there.

## `sources/binutils-gdb/sim/lm32/sem.c`
Function-per-instruction version of LM32 semantics, again machine-generated from CGEN, with `FAST_P` selecting alternate symbol names and suppressing `CGEN_TRACE_RESULT`. Each `SEM_FN_NAME(lm32bf,...)` implements one instruction’s register/memory/branch behavior and returns next `SEM_PC`; the bottom `sem_fns[]` table and `init_idesc_table` install either `sem_fast` or `sem_full` handlers after validating machine compatibility via `CGEN_INSN_MACH_HAS_P`. Dependencies are `sim-main.h`, `cgen-mem.h`, `cgen-ops.h`, and trap/user helpers declared elsewhere. Study note: this is the clearest file for exact LM32 ISA behavior, while `sem-switch.c` is the same logic optimized for dispatch style.

## `sources/binutils-gdb/sim/lm32/sim-if.c`
LM32 simulator front door for libsim/GDB integration. `sim_open` allocates simulator state/CPU storage, sets defaults (`STATE_MODEL_NAME="lm32"`, strict alignment, big-endian target), parses args, auto-analyzes the program image, and if no memory exists at start address it infers a memory region from `.boot/.text/.data/.bss` and `_fstack`; it then opens the CGEN CPU descriptor/disassembler. `sim_create_inferior` sets the initial PC from BFD and refreshes argv/env copies for debug mode. Risk: startup depends on `_fstack` when auto-allocating memory, so binaries without that symbol fail unless the user supplies `--memory-region`.

## `sources/binutils-gdb/sim/lm32/sim-main.h`
Primary LM32 simulator header that ties libsim, CGEN, LM32 opcode descriptions, and LM32-specific helpers together. It defines `WITH_SCACHE_PBB 1`, the per-CPU arch payload `struct lm32_sim_cpu` containing `LM32BF_CPU_DATA` when CPU macros are enabled, overrides `SIM_CORE_SIGNAL` to route faults to `lm32_core_signal`, and declares trap/user helper entry points consumed by generated semantics. Integration role is ABI-level: any LM32 C file including it gets the right CPU layout, core-fault behavior, and helper prototypes. Study note: the `WANT_CPU_*` gating means struct layout depends on compile context, which is a common libsim/CGEN sharp edge.

## `sources/binutils-gdb/sim/lm32/traps.c`
LM32 exception, syscall, branch-return, CSR-write, and memory-fault handling. `lm32bf_divu_insn`/`lm32bf_modu_insn` either compute results or convert divide-by-zero into `SIM_SIGFPE`/architectural exception-vector branches; `lm32bf_break_insn` and `lm32bf_scall_insn` similarly choose between host stop/syscall emulation and guest exception delivery depending on `STATE_ENVIRONMENT`; `lm32bf_b_insn` restores interrupt-enable state when branching via exception-return registers 30/31; `lm32bf_wcsr_insn` gives `LM32_CSR_IP` write-one-to-clear semantics. `lm32_core_signal` maps unmapped/unaligned accesses into LM32 exception state updates plus simulator halt. Risk/study note: this file is where architectural behavior diverges by environment, so debugging OS-vs-bare-metal mismatches starts here.

## `sources/binutils-gdb/sim/lm32/user.c`
Stub implementation for LM32 “user defined” instructions. `lm32bf_user_insn` currently ignores operands and immediate and always returns `0`, even though semantics in generated code write that value to the destination register. Integration role is placeholder extensibility. Risk: programs using LM32 custom instructions will silently get bogus results unless this hook is replaced.

## `sources/binutils-gdb/sim/m32c/cpu.h`
Core public header for the hand-written M32C/R8C minisim. It defines CPU-family selectors (`CPU_R8C`, `CPU_M16C`, `CPU_M32CM`, `CPU_M32C`), register-bank/state structs (`reg_bank_type`, `regs_type`), flag bits, the `reg_id` enum, step-result encoding macros, and the major execution/decode/register APIs. Dependencies flow outward to almost every `sim/m32c` source file. Study note: this header exposes a very global-state architecture (`regs`, `addr_mask`, `decode_opcode`, `step_result`), so most simulator behavior is coordinated through shared globals rather than opaque simulator objects.

## `sources/binutils-gdb/sim/m32c/gdb-if.c`
GDB-facing adapter for the M32C minisim, wrapping the global-state simulator in a single fake `SIM_DESC`. `sim_open` initializes memory/registers, selects machine from BFD, and stores callbacks; `sim_load`, `sim_create_inferior`, `sim_read`, `sim_write`, `sim_fetch_register`, and `sim_store_register` bridge GDB operations to minisim globals and endian conversions via `get_le`/`put_le`. `sim_resume` loops `decode_opcode()` until step/stop/exit, with optional `TIMER_A` updates and Ctrl-C stop handling; command support is minimal (`sim trace`, `sim verbose`). Risks: only one live simulator instance is supported, many architectural registers are stubbed/unimplemented, and `m32c_sim_reg_intb` fetch appears to combine `r_intbl` twice rather than `r_intbh:r_intbl`.

## `sources/binutils-gdb/sim/m32c/int.c`
Implements M32C interrupt entry sequencing. `trigger_interrupt` pushes PC/flags onto the current stack in A16 vs A24 layouts, clears interrupt/decimal flags, optionally clears user mode, and loads the vector from memory; the public wrappers choose fixed, `INTB`-based, or peripheral-vector entry and handle peripheral priority/IR clearing. It depends on register and memory helpers from `cpu.h`/`mem.h`. Study note: this file is the concrete model for stack frame shape on interrupt entry, which matters when validating exception-return behavior.

## `sources/binutils-gdb/sim/m32c/int.h`
Small interface header for interrupt injection helpers: `trigger_fixed_interrupt`, `trigger_based_interrupt`, and `trigger_peripheral_interrupt`. It exists so timer/memory/peripheral code can raise architectural interrupts without pulling in `int.c` internals. No visible risks beyond the intentionally tiny API surface.

## `sources/binutils-gdb/sim/m32c/load.c`
Object loader and machine selector for the M32C minisim. `m32c_set_mach` maps BFD machine IDs to `m32c_set_cpu` and decode function choice, while `m32c_load` copies all `SEC_LOAD` sections into simulator memory, tracks the highest loaded address, and sets the initial PC either from vector locations for `srec` targets or `prog->start_address` otherwise. It depends on BFD section APIs plus `mem_put_blk` and global register state. Risks: unsupported/unknown machine IDs leave `decode_opcode` null, and loader policy for S-records is architecture-specific and somewhat ad hoc.

## `sources/binutils-gdb/sim/m32c/load.h`
Header for the M32C loader layer. It exports `default_machine`, `m32c_set_mach`, and `m32c_load`, allowing both standalone and GDB modes to share program-loading behavior. Integration role is simple but central because machine selection and PC initialization originate here.

## `sources/binutils-gdb/sim/m32c/local.mk`
Automake fragment for building the M32C simulator and its code generator. It enables `-DTIMER_A`, assembles `libsim.a` from hand-written sources plus generated `m32c.c`/`r8c.c`, builds a standalone `run` binary, and defines special rules for the build-time `opc2c` generator using host/build toolchains. Important detail: `opc2c` leak detection is disabled under ASan (`ASAN_OPTIONS=detect_leaks=0`) because the generator intentionally leaks. Study note: ABI-relevant decode sources are generated artifacts, so build reproducibility depends on these rules.

## `sources/binutils-gdb/sim/m32c/main.c`
Standalone CLI entry point for the M32C minisim. It parses options for tracing, verbose mode, raw/tcp console, disassembly, and default machine; loads a BFD object with `m32c_load`; then repeatedly disassembles, executes one `decode_opcode()` step, counts cycles, traces register changes, and optionally advances Timer A. Dependencies include most of the minisim subsystems plus optional networking/termios. Risks: this path is separate from libsim/GDB integration, so behavior differences can arise, especially around console handling and process exit.

## `sources/binutils-gdb/sim/m32c/mem.c`
Full memory model and several device/peripheral shims for the M32C minisim. Memory is lazily allocated via a 3-level sparse page-table-like structure (`pt`, `L1_BITS/L2_BITS/OFF_BITS`); reads/writes support tracing and counters, and specific MMIO addresses emulate LEDs, UART console, syscall trap ports (`0x400`..`0x403`), and optional Timer A registers/interrupt status. It also owns raw-console setup/restore and `update_timer_a`, which decrements the timer, raises pending IC bits, and triggers peripheral interrupts when priority rules allow. Major risks: address `0` dereference mutates global execution state in `mem_ptr`, device behavior is baked into magic addresses, and the simulator conflates memory and I/O side effects in one file.

## `sources/binutils-gdb/sim/m32c/mem.h`
Public API for the minisim memory subsystem: typed loads/stores, block transfers, stats, sign extension, and console restoration. It also exports `m32c_use_raw_console`, which couples CLI/UI state to the memory/device layer. Integration role is broad because virtually all decode and syscall code uses these helpers.

## `sources/binutils-gdb/sim/m32c/misc.c`
Small utilities: `bcd2int`, `int2bcd`, and `comma`. `comma` returns pointers into a rotating static buffer pool, which is convenient for debug prints but not thread-safe or reentrant. Integration role is purely support code for trace/stat output and any BCD-oriented instruction helpers elsewhere.

## `sources/binutils-gdb/sim/m32c/misc.h`
Header for the misc utility layer. It exposes BCD conversion and formatted-number helpers with no additional state. Study note: because `comma` returns borrowed static storage, callers should not assume long-lived results.

## `sources/binutils-gdb/sim/m32c/opc2c.c`
Build-time generator that converts `.opc` instruction description files into C decode/semantics code for the M32C minisim. It parses opcode comment blocks, variable fields, optional `VARY` constraints, and attached semantic source lines into `opcode`/`Vary` structures; builds a nested `Indirect[256]` decision tree; then emits `GETBYTE`/`switch`-based decode code and shared semantics labels. Dependencies are only libc and build environment, but this tool directly shapes generated execution sources listed in `local.mk`. Risks/study notes: it intentionally leaks memory, uses many globals/static buffers, and the generator logic is the real source of truth for opcode decoding collisions or aliasing.

## `sources/binutils-gdb/sim/m32c/reg.c`
Central register/flag implementation and a large share of simulator global state. It defines globals like `regs`, `m32c_cpu`, `decode_opcode`, masks, heap/stack trackers, trace knobs, and implements CPU-family selection, register banking, composite register access (`r2r0`, `a1a0`, etc.), condition evaluation, flag-update helpers, and trace/dump output. Integration role is foundational because all execution, memory, interrupt, and syscall code reads or mutates this state. Risks: heavy reliance on globals makes the simulator non-reentrant; stack/heap collision handling exits the process directly; flag logic is architecture-width-sensitive and worth checking first when arithmetic instructions misbehave.

## `sources/binutils-gdb/sim/m32c/srcdest.c`
Addressing-mode decoder and generic source/destination accessor layer for M32C instructions. It parses displacement bytes from the instruction stream (`disp8/16/20/24`), supports indirect/indexed forms via global decode modifiers, maps many encoded modes to `srcdest` structs, and provides `get_src`/`put_dest` plus bit-addressing helpers. Dependencies are tight with `cpu.h` and `mem.h`, and generated opcode decoders likely call into these helpers. Risks: decode behavior depends on mutable globals (`src_indirect`, `dest_indirect`, addends), so correct sequencing in generated code matters; several mode tables are dense and architecture-specific, making this a prime audit target for addressing bugs.

## `sources/binutils-gdb/sim/m32c/syscalls.c`
Implements host-facing syscall emulation for M32C newlib-style software traps. It marshals arguments from registers/stack differently for A16 vs A24 (`arg()`), copies buffers between target memory and host memory, and handles a subset of syscalls including `exit`, `open`, `close`, `read`, `write`, `gettimeofday`, `kill`, and heap-top tracking via syscall `11`. Integration role spans both standalone and GDB modes because callbacks may be provided by libsim or it may fall back to host libc syscalls directly. Risks: syscall coverage is partial, ABI handling is manual, and several results are funneled through global `step_result` side effects rather than a structured trap path.

## `sources/binutils-gdb/sim/m32c/syscalls.h`
Header exposing `set_callbacks` and `m32c_syscall`. It is the bridge between memory-mapped syscall trigger logic and host callback installation in GDB mode. No visible complexity beyond defining that coupling.

## `sources/binutils-gdb/sim/m32c/timer_a.h`
Tiny header defining the `Timer_A` state struct and `update_timer_a`. This is the entire visible ABI for the optional timer peripheral enabled by `-DTIMER_A`. Study note: because timer state is global and plain, device emulation code writes fields directly rather than through accessor functions.

## `sources/binutils-gdb/sim/m32c/trace.c`
Tracing/disassembly support for the M32C minisim. It wraps BFD/disassembler APIs to read target memory, filters and sorts symbols, optionally loads source files for line correlation, and `sim_disasm_one` prints source context, symbol context, raw bytes, and decoded instruction text for the current PC. Integration depends on `current_bfd` being set by `sim_disasm_init` and on minisim memory/register APIs. Risks: heavy static state means one-program-at-a-time assumptions, and source lookup strips path prefixes heuristically, which can mismatch duplicate filenames.

## `sources/binutils-gdb/sim/m32c/trace.h`
Header for the tracing layer, exposing `sim_disasm_init` and `sim_disasm_one`. It lets both standalone execution and possibly debug paths share the same disassembly frontend. Minimal surface, no extra state declared here.

## `sources/binutils-gdb/sim/m32r/arch.c`
Machine-generated table of supported M32R simulator machines. `m32r_sim_machs[]` conditionally lists `m32r_mach`, `m32rx_mach`, and `m32r2_mach` depending on compile-time `HAVE_CPU_*` macros, terminating with `0` for libsim discovery. Integration role is simple but required for simulator selection. Study note: supported variants are decided at build time, not runtime probing.

## `sources/binutils-gdb/sim/m32r/arch.h`
Generated architectural constants for M32R simulators. It fixes `TARGET_BIG_ENDIAN`, defines integer aliases (`WI`, `UWI`, `AI`, `IAI`), enumerates `MODEL_TYPE` values, and enumerates `UNIT_TYPE` execution resources for different cores; `MAX_UNITS` is `2` despite many unit enums, implying per-insn timing tables use a bounded number of simultaneous unit slots. This header feeds other generated CGEN sources. Risk: model/unit enums are generator-owned ABI, so table order must stay synchronized with generated timing/model code.

## `sources/binutils-gdb/sim/m32r/cpu.c`
Machine-generated accessor layer for M32R CPU state. It exposes typed get/set functions for `h_pc`, general registers, control registers, accumulator, condition bit, PSW, backup PSWs, and lock state, mostly via `CPU(...)`, `GET_H_*`, and `SET_H_*` macros from `sim-main.h`. Integration role is to provide uniform callback targets for libsim/CGEN register access. Study note: this file contains no policy, only state plumbing, so architectural bugs will usually be elsewhere unless register aliasing itself is wrong.
