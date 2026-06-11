## `sources/binutils-gdb/sim/aarch64/aarch64-sim.h`
Purpose: defines the per-core private simulator state for AArch64 and the simulator-visible register numbering used by the GDB/sim bridge.

Important symbols/configuration:
- `struct aarch64_sim_cpu` stores integer regs `gr[33]`, FP/vector regs `fr[32]`, `pc`, `CPSR`, `FPSR`, `FPCR`, `nextpc`, decoded `instr`, and thread pointer `tpidr`.
- `gr[32]` is a deliberate extra slot used as a hardwired zero register backing store.
- `AARCH64_SIM_CPU(cpu)` casts `CPU_ARCH_DATA(cpu)` to the architecture-private state.
- `aarch64_regno` maps simulator/GDB register numbers: GPRs `0..31`, FP regs `32..63`, then `PC`, `CPSR`, `FPSR`.

Dependencies:
- Uses `GRegister`/`FRegister` from `cpustate.h`.
- Relies on `CPU_ARCH_DATA` from the shared sim framework.

Integration role:
- Central data contract between register/state helpers (`cpustate.c`), memory/execution code, and the GDB-facing interpreter (`interp.c`).

Risks:
- The exposed register numbering only includes `FPSR`, not `FPCR` or `tpidr`, so external register access is intentionally incomplete.
- Zero-register behavior depends on higher-level helpers respecting the extra `gr[32]` convention.

Study notes:
- Read this first; it explains why later helpers special-case `R31` and why `aarch64_update_PC` rezeros `gr[32]`.

## `sources/binutils-gdb/sim/aarch64/cpustate.c`
Purpose: implements AArch64 CPU state accessors and mutation logic for general registers, flags, PC flow, floating-point/vector registers, and a few system registers.

Important symbols/configuration:
- `reg_num(reg)` maps architectural `R31` either to actual `SP` or to synthetic zero register slot `32`, depending on `r31_is_sp`.
- GPR setters/getters: `aarch64_{get,set}_reg_{u64,s64,u32,s32,u16,s16,u8,s8}`.
- 32-bit GPR writes explicitly zero the upper 32 bits before storing, matching AArch64 W-register semantics.
- PC flow helpers: `aarch64_get_PC`, `aarch64_get_next_PC`, `aarch64_set_next_PC`, `aarch64_set_next_PC_by_offset`, `aarch64_update_PC`, `aarch64_save_LR`.
- CPSR handling is narrowed to `NZCV` via `CPSR_ALL_FLAGS`; `decode_cpsr` is only for trace formatting.
- FP/vector accessors cover scalar half/float/double, 128-bit raw register copies, and typed vector lane access via `GET_VEC_ELEMENT` / `SET_VEC_ELEMENT`.
- `aarch64_set_FPSR` masks to `FPSR_ALL_FPSRS`; `aarch64_set_FPCR` stores raw value without masking.

Dependencies:
- Uses `sim-main.h`, `sim-signal.h`, `simulator.h`, `libiberty.h`, and `aarch64-sim.h`.
- Uses simulator tracing and halting hooks: `TRACE_REGISTER`, `TRACE_REGISTER_P`, `sim_engine_halt`, `CPU_STATE`.
- Depends on type/enum definitions from `cpustate.h`.

Integration role:
- This is the architectural state API used by instruction execution, decode/execute helpers, memory/system emulation, and the GDB register bridge in `interp.c`.

Risks:
- `aarch64_get_FP_half` / `aarch64_set_FP_half` fake half precision by packing/unpacking through a `float` with one 16-bit half-word zeroed. This is a representation shortcut, not IEEE-754 half conversion.
- `aarch64_reg_set` in `interp.c` feeds FP registers through `aarch64_set_FP_double((double) val)`, so debugger register writes likely do numeric conversion rather than raw bit-preserving writes.
- Vector element bounds violations halt the simulator with `SIM_SIGBUS`; callers must validate lane counts precisely.
- `FPCR` is unmasked while `FPSR` is masked, so control-register validation is looser.

Study notes:
- Focus on the `R31`/`SP`/`ZR` split and the zeroing behavior on 32-bit writes; those are easy places for instruction emulation bugs.
- The trace messages reveal intended semantics and are useful for understanding control-flow updates.

## `sources/binutils-gdb/sim/aarch64/cpustate.h`
Purpose: declares the public architectural state API and defines the core register/value types used across the simulator.

Important symbols/configuration:
- `GReg` enumerates `R0..R31` with aliases `FP=R29`, `LR=R30`, `SP=R31`, `ZR=R31`.
- `VReg` enumerates `V0..V31`.
- `GRegister` union overlays signed/unsigned 8/16/32/64-bit views, with host-endianness-specific layout for big-endian hosts.
- `FRegister` union overlays scalar float/double plus raw/vector integer and floating lane arrays for 128-bit SIMD state.
- `FlagIdx` / `FlagMask` define CPSR bits in `V,C,Z,N` order; `CPSR_ALL_FLAGS` limits simulator handling to those flags.
- `FPSRIdx` / `FPSRMask` define modeled exception bits; `FPSR_ALL_FPSRS` is the allowed mask.
- Declares all GPR, FP, vector, PC, CPSR/FPSR, thread-id, and FPCR accessors.
- `aarch64_get_instr(cpu)` is a macro directly reading `AARCH64_SIM_CPU(cpu)->instr`.

Dependencies:
- Pulls `sim/sim.h` and `sim-main.h` for `sim_cpu` and simulator core types.
- The instruction accessor macro depends on `AARCH64_SIM_CPU` from `aarch64-sim.h`, but that header is not included here; inclusion order matters in users.

Integration role:
- Shared contract between execution logic, memory/system helpers, and GDB interface code.

Risks:
- The comment “Some instructions mix these access modes (e.g. `ADD X0, X1, W2`)" is conceptual; the API itself relies on callers choosing the correct accessor, so misuse is easy.
- The header exposes only a subset of system state; not all architectural registers are modeled here.
- Inclusion coupling around `aarch64_get_instr` can create fragile compile dependencies.

Study notes:
- This file is the authoritative map for register naming, aliasing, and typed register views.
- The unions show the simulator is storing raw bits and reinterpreting them, rather than modeling separate physical subregisters.

## `sources/binutils-gdb/sim/aarch64/decode.h`
Purpose: provides decode-time enums and inline bitfield helpers for classifying AArch64 instruction words.

Important symbols/configuration:
- Condition and addressing enums: `CondCode`, `WriteBack`, `Scaling`, `ScaleShift`, `Extension`, `Shift`.
- Bit utilities: `mask32`, `mask64`, `pick32`, `pick64`, `pickshift32`, `pickbits32`, `pickbits64`, `uimm`, `simm32`, `simm64`.
- Dispatch helpers break the 32-bit instruction word into major decode groups: `dispatchGroup`, `dispatchPseudo`, `dispatchDPImm`, `dispatchLS`, `dispatchDPReg`, `dispatchBrExSys`.
- Corresponding enums document opcode space partitioning: `DispatchGroup`, `DispatchPseudo`, `DispatchDPImm`, `DispatchLS`, `DispatchDPReg`, `DispatchBr`.

Dependencies:
- Includes `cpustate.h`, though most content is self-contained bit manipulation.
- Intended for decoder/executor code not shown here.

Integration role:
- Forms the low-level decoding vocabulary for routing instruction words into execution routines.

Risks:
- `mask32` uses `((1 << nbits) - 1) << lo`; shifting a 32-bit `1` by 32 would be undefined. Visible callers likely avoid full-width ranges, but the helper itself is not fully defensive.
- `mask64` uses `1L`; correctness depends on `long` width being sufficient for intended ranges on host platforms.
- `pick32`/`pick64` do masking only, not right-shifting; callers must choose between `pick*` and `pickbits*` carefully.

Study notes:
- The enum names encode the ARM ARM decode tree and are useful for mapping simulator control flow to instruction classes.
- The TODO explicitly says AdvSIMD secondary decode is incomplete in this header layer.

## `sources/binutils-gdb/sim/aarch64/interp.c`
Purpose: connects the AArch64 simulator core to the generic GDB/sim framework: process startup, symbol handling, register access, PC hooks, and top-level simulator open/run.

Important symbols/configuration:
- Symbol-table helpers: `remove_useless_symbols`, `compare_symbols`, `aarch64_get_func`.
- Inferior startup: `sim_create_inferior` initializes PC from `bfd_get_start_address`, refreshes argv/env copies, optionally filters/sorts symbols, and calls `aarch64_init`.
- Endian helpers: `get_le`, `put_le` marshal register values to/from debugger buffers as little-endian byte sequences.
- Register bridge: `aarch64_reg_get` and `aarch64_reg_set` translate simulator register numbers defined in `aarch64-sim.h`.
- PC bridge: `aarch64_pc_get`, `aarch64_pc_set`.
- Lifecycle: `sim_open`, `free_state`, `sim_engine_run`.

Dependencies:
- BFD and GDB/sim infrastructure: `bfd.h`, `sim/callback.h`, `sim/sim.h`, `gdb/signals.h`, `sim-main.h`, `sim-options.h`, `simulator.h`, `memory.h`.
- Uses framework allocation/configuration hooks such as `sim_state_alloc`, `sim_cpu_alloc_all_extra`, `sim_parse_args`, `sim_analyze_program`, `sim_config`, `sim_do_commandf`.
- Uses AArch64 core entry points like `aarch64_init`, `aarch64_run`, `aarch64_init_LIT_table`.

Integration role:
- This is the architecture plugin entrypoint consumed by generic simulator infrastructure and by GDB’s `target sim`.

Risks:
- `reg_size` returns bit counts (`32` or `64`), but `aarch64_reg_get/set` compare `length` against that value and pass it as a byte count to `put_le/get_le`. If `length` is in bytes, this is a unit mismatch and likely a bug.
- FP register debugger access uses `aarch64_get_FP_double` and `aarch64_set_FP_double((double) val)`, which appears to expose only a 64-bit floating interpretation, not raw SIMD/FP register bits.
- `remove_useless_symbols` calls `strstr(sym->name, ...)` before checking `sym->name == NULL`; that order is unsafe if null names are possible.
- `sim_open` hardcodes `current_alignment = NONSTRICT_ALIGNMENT`, explicitly weakening alignment enforcement relative to architectural options.

Study notes:
- Best file for understanding framework integration and externally visible register numbering.
- Compare the register bridge carefully with `aarch64_regno` and `cpustate.c`; the mismatches are the highest-signal review point here.

## `sources/binutils-gdb/sim/aarch64/local.mk`
Purpose: Automake fragment defining how the AArch64 simulator static library and `run` utility are built.

Important symbols/configuration:
- `nodist_%C%_libsim_a_SOURCES = %D%/modules.c` marks generated/non-distributed source.
- `%C%_libsim_a_SOURCES = $(common_libcommon_a_SOURCES)` reuses shared simulator common sources.
- `%C%_libsim_a_LIBADD` adds AArch64-specific objects: `cpustate.o`, `interp.o`, `memory.o`, `sim-resume.o`, `simulator.o`, plus generated/common hardware objects.
- `$(%C%_libsim_a_OBJECTS) $(%C%_libsim_a_LIBADD): %D%/hw-config.h` establishes a generated-header dependency.
- Overrides `%D%/modules.o: %D%/modules.c` to prevent incorrect fallback to `common/modules.c`.
- Defines `%D%/run` linked from `nrun.o`, local `libsim.a`, and `$(SIM_COMMON_LIBS)`.

Dependencies:
- Heavily coupled to higher-level `sim/Makefile.am` variables/macros such as `%C%`, `%D%`, `SIM_NEW_COMMON_OBJS`, `SIM_HW_DEVICES`, `SIM_COMMON_LIBS`.

Integration role:
- Build-system glue that turns this directory into a simulator backend and standalone runner.

Risks:
- Correctness depends on external Automake variable expansion; this file is not self-sufficient.
- The explicit modules override suggests a fragile wildcard/generation interaction in the common build system.

Study notes:
- Useful mainly to identify the compilation unit set and generated-file dependency chain.
- Confirms `modules.c` and `hw-config.h` are build-generated inputs even though their contents are not shown.

## `sources/binutils-gdb/sim/aarch64/memory.c`
Purpose: implements simulator memory read/write helpers, block/pointer access, trap-on-invalid-memory behavior, and basic heap/stack layout helpers.

Important symbols/configuration:
- `FETCH_FUNC64`, `FETCH_FUNC32`, `STORE_FUNC` macro families generate typed unaligned accessors for 8/4/2/1-byte loads/stores.
- Accessors use `sim_core_read_unaligned_*` / `sim_core_write_unaligned_*` with `read_map` / `write_map`.
- `aarch64_get_mem_long_double` / `aarch64_set_mem_long_double` move 128-bit FP/vector values as two 64-bit chunks.
- `aarch64_get_mem_blk` reads a buffer and halts with `SIM_SIGBUS` on short read.
- `aarch64_get_mem_ptr` translates guest address to host pointer, halting on failure.
- `STACK_TOP` policy is consumed here for stack/heap placement; heap base comes from symbol `"end"` or `"_end"` or falls back below the stack.

Dependencies:
- Includes `memory.h`, `simulator.h`, `sim-core.h`, `sim-signal.h`, `libiberty.h`.
- Uses `TRACE_MEMORY`, `sim_engine_halt`, `sim_io_eprintf`, `trace_sym_value`, `CPU_STATE`, `aarch64_get_PC`.

Integration role:
- Shared memory abstraction for load/store execution and runtime support such as `sbrk` assumptions.

Risks:
- Comments explicitly note alignment faults controlled by `SCTRLR_ELx.A` are not modeled; all accesses use unaligned helpers.
- `aarch64_get_mem_blk` zeroes the whole destination buffer on partial read before halting, which may hide the extent of successful partial transfer during debugging.
- Heap-start discovery depends on linker symbols `"end"`/`"_end"`; fallback behavior is heuristic.
- `aarch64_get_stack_start` logs oversized executables via `mem_error` but still returns `STACK_TOP`; no immediate halt is visible here.

Study notes:
- This file shows the simulator favors permissive memory behavior and delegates most faulting to generic sim-core.
- Heap/stack policy matters for semihosting/libgloss interactions even though syscall code is not shown.

## `sources/binutils-gdb/sim/aarch64/memory.h`
Purpose: declares the AArch64 memory accessor API and exposes the fixed stack-top constant used by the simulator runtime.

Important symbols/configuration:
- Typed load/store declarations for signed/unsigned 8/16/32/64-bit values plus `FRegister` 128-bit transfers.
- Block/pointer accessors: `aarch64_get_mem_blk`, `aarch64_get_mem_ptr`.
- Process layout helpers: `aarch64_get_heap_start`, `aarch64_get_stack_start`.
- `#define STACK_TOP 0x07FFFF00` fixes the initial stack ceiling.

Dependencies:
- Includes `simulator.h` for `sim_cpu` and `FRegister`.

Integration role:
- Interface layer between execution logic and the sim-core-backed implementation in `memory.c`.

Risks:
- The hardcoded `STACK_TOP` is a simulator policy choice, not dynamically derived from target ABI or loaded image layout.
- Pointer-returning API exposes translated host memory directly; callers must respect simulator ownership/lifetime rules.

Study notes:
- Small but important for understanding guest address-space conventions in this backend.

## `sources/binutils-gdb/sim/aarch64/sim-main.h`
Purpose: thin adapter header connecting the AArch64 simulator sources to common simulator base definitions.

Important symbols/configuration:
- Only includes `sim-basics.h` and `sim-base.h`.

Dependencies:
- Entirely dependent on shared `sim/common` headers.

Integration role:
- Acts as the local “main simulator header” expected by other files in this directory.

Risks:
- No local declarations; all semantics come from included common headers, so portability and type behavior are defined elsewhere.

Study notes:
- Minimal wrapper; its value is mainly conventional include naming within the simulator tree.
