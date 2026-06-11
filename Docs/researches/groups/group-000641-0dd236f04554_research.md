## `sources/binutils-gdb/sim/pru/interp.c`
- Purpose: core TI PRU simulator runtime. It initializes CPU state, maps simulator register/PC callbacks, executes one instruction at a time, handles PRU-specific transfers (`XIN`/`XOUT`/`XCHG`), syscall emulation, loop hardware semantics, and standalone memory-region setup.
- Important symbols/config: `abort_on_dmem_zero_access`; endian helpers `pru_extract_unsigned_integer`/`pru_store_unsigned_integer`; subregister helpers `extract_regval`/`write_regval`; IMEM/ELF address translators; `pru_reg2dmem` and `pru_dmem2reg`; `set_initial_gprs`; `sim_step_once`; `sim_open`; `sim_create_inferior`; PRU option `error-null-deref`.
- Dependencies/integration: relies on `pru.h` macros/state layout, opcode decode via `pru_find_opcode` and generated `pru.isa`, and generic GNU sim services (`sim_core_*`, `sim_engine_halt`, `sim_parse_args`, `sim_syscall`, event ticking). It is the architecture entrypoint used by both standalone `run` and GDB `target sim`.
- Risks/study notes: address-space behavior is partly synthetic (`PC_ADDR_SPACE_MARKER` splits IMEM/DMEM for ELF/GDB); memory checks differ between standalone and GDB mode; `r30/r31` are forcibly zeroed after every step as I/O-only registers; MAC mode side effects happen on `XOUT` and/or every cycle depending on mode; cycle model is intentionally approximate except fixed penalties for `LBBO/SBBO/LBCO/SBCO`.

## `sources/binutils-gdb/sim/pru/local.mk`
- Purpose: Automake fragment for building the PRU simulator library and standalone runner.
- Important symbols/config: `%C%_libsim_a_LIBADD` pulls in common sim objects plus `interp.o` and `sim-resume.o`; `noinst_PROGRAMS += %D%/run`; generated `modules.c` override prevents accidental use of `common/modules.c`.
- Dependencies/integration: depends on top-level sim make variables such as `SIM_NEW_COMMON_OBJS`, `SIM_HW_DEVICES`, `SIM_COMMON_LIBS`, and generated `hw-config.h`.
- Risks/study notes: no explicit per-target CPP flags here; architecture behavior is mostly driven by shared sim infrastructure plus `interp.c`.

## `sources/binutils-gdb/sim/pru/pru.h`
- Purpose: PRU simulator ABI/header defining machine constants, instruction-field convenience macros, simulator state layout, and helper aliases used heavily by `interp.c` and generated ISA code.
- Important symbols/config: IMEM/DMEM defaults (`IMEM_ADDR_DEFAULT`, `DMEM_DEFAULT_SIZE`, `IMEM_DEFAULT_SIZE`); XFR device IDs; register-field macros (`RS1`, `RS2`, `RDSEL`, `BURSTLEN`, `XFR_LENGTH`); signal macros `RAISE_SIGILL`/`RAISE_SIGINT`; MAC register enum; `struct pru_regset`.
- Dependencies/integration: includes `opcode/pru.h` for field extractors and selector enums; `PRU_SIM_CPU(cpu)` ties GNU sim’s `CPU_ARCH_DATA` to `struct pru_regset`; `pru.isa` expansion depends on these macros.
- Risks/study notes: many semantics are encoded as macros rather than functions, so debugging requires expanding macro context; scratchpads are allocated as `[256][32]`, which is simple but memory-heavy; `pc` is stored as 16-bit word address while external interfaces use byte addresses.

## `sources/binutils-gdb/sim/pru/sim-main.h`
- Purpose: minimal PRU simulator bridge header to shared sim base types.
- Important symbols/config: only includes `sim-basics.h` and `sim-base.h`.
- Dependencies/integration: provides the common type surface needed by PRU sources without adding PRU-local declarations.
- Risks/study notes: intentionally thin; real architecture state is in `pru.h`.

## `sources/binutils-gdb/sim/riscv/acinclude.m4`
- Purpose: configure-time selection of RISC-V simulator word size.
- Important symbols/config: computes `SIM_RISCV_BITSIZE`, default `64`, overridden to `32` for `riscv32*` targets, then `AC_SUBST`s it.
- Dependencies/integration: consumed by `sim/riscv/local.mk` as `-DWITH_TARGET_WORD_BITSIZE=$(SIM_RISCV_BITSIZE)`.
- Risks/study notes: only visible choices are 32/64 in target matching, though later code contains RV128 scaffolding behind preprocessor guards.

## `sources/binutils-gdb/sim/riscv/interp.c`
- Purpose: top-level RISC-V simulator control flow and lifecycle wrapper.
- Important symbols/config: `sim_engine_run` infinite step/event loop; `sim_open` allocates arch state, selects default model name (`RV32G`/`RV64G`), sets little-endian target order and syscall map; `sim_create_inferior` sets PC and stack/env via `initialize_env`.
- Dependencies/integration: delegates actual decode/execute to `step_once` in `sim-main.c`, machine descriptions to `riscv_sim_machs`, state definitions to `riscv-sim.h`, and newlib syscall translation via `target-newlib-syscall.h`.
- Risks/study notes: defaults environment to `VIRTUAL_ENVIRONMENT`; memory is auto-created with `memory-size` if absent; cleanup path is careful but architecture logic is intentionally centralized elsewhere.

## `sources/binutils-gdb/sim/riscv/local.mk`
- Purpose: build rules for the RISC-V simulator.
- Important symbols/config: `AM_CPPFLAGS_%C% = -DWITH_TARGET_WORD_BITSIZE=$(SIM_RISCV_BITSIZE)`; library includes `interp.o`, `machs.o`, `sim-main.o`, `sim-resume.o`; standalone `run` links `nrun.o` plus `libsim.a`.
- Dependencies/integration: depends on configure substitution from `acinclude.m4` and shared sim object lists.
- Risks/study notes: compile-time word size controls significant code shape, including which `SIM_MACH` objects exist.

## `sources/binutils-gdb/sim/riscv/machs.c`
- Purpose: static machine/model registry for RV32/RV64/RV128 variants.
- Important symbols/config: empty hooks `riscv_model_init`, `riscv_init_cpu`, `riscv_prepare_run`; `rv32_models`/`rv64_models`/`rv128_models` generated from `model_list.def`; `riscv_sim_machs[]` ordered largest-to-smallest XLEN.
- Dependencies/integration: uses GNU sim `SIM_MACH`/`SIM_MODEL` tables and `WITH_TARGET_WORD_BITSIZE`; `sim_open` exposes `riscv_sim_machs`.
- Risks/study notes: model init hooks currently do nothing, so extension differences are mostly inferred later from selected model name and `misa` setup.

## `sources/binutils-gdb/sim/riscv/machs.h`
- Purpose: enums for RISC-V model IDs and machine attributes.
- Important symbols/config: `MODEL_TYPE` expands `model_list.def` three times for RV32/RV64/RV128; `MACH_ATTR` defines `MACH_RV32I`, `MACH_RV64I`, `MACH_RV128I`.
- Dependencies/integration: included by `machs.c`; enum ordering must align with generated machine/model tables.
- Risks/study notes: model namespace is dense but mechanically generated, so edits should go through `model_list.def`.

## `sources/binutils-gdb/sim/riscv/model_list.def`
- Purpose: single source of truth for supported RISC-V extension-set suffixes.
- Important symbols/config: macro invocations for `G`, `I`, `IM`, `IMA`, `IA`, `GC`, `IC`, `IMC`, `IMAC`, `IAC`, `E`, `EM`, `EMA`, `EA`, `EC`, `EMC`, `EMAC`, `EAC`.
- Dependencies/integration: reused by both `machs.c` and `machs.h` to generate models and enum values.
- Risks/study notes: this is a pure code-generation list; model behavior still depends on other code interpreting model names/extensions.

## `sources/binutils-gdb/sim/riscv/riscv-sim.h`
- Purpose: architecture state definitions and public simulator-local declarations for RISC-V.
- Important symbols/config: `struct riscv_sim_cpu` with GPR/FPR unions using ABI names, `pc`, and CSR struct generated from `opcode/riscv-opc.h`; `struct riscv_sim_state` tracks LR/SC reservations; `DEFAULT_MEM_SIZE`; `RISCV_XLEN(cpu)`.
- Dependencies/integration: shared by `interp.c` and `sim-main.c`; CSR layout follows opcode header macros; GNU sim arch state is accessed via `RISCV_SIM_CPU`/`RISCV_SIM_STATE`.
- Risks/study notes: reservation tracking is a linked list on simulator state, so correctness depends on explicit maintenance in atomic instructions.

## `sources/binutils-gdb/sim/riscv/sim-main.c`
- Purpose: main RISC-V decode/execute implementation, register/CSR accessors, CPU init, and argv/env stack setup.
- Important symbols/config: opcode hash table `riscv_hash`; XLEN guards `RISCV_ASSERT_RV32/RV64`; execution split into `execute_i`, `execute_m`, `execute_a`, `execute_c`; `step_once`; register callbacks `reg_fetch`/`reg_store`; `initialize_cpu`; `initialize_env`.
- Dependencies/integration: depends on `opcode/riscv.h` and `riscv_opcodes` for decode/match tables, GNU sim memory APIs for aligned/unaligned accesses, `sim_syscall` for `ecall`, and `sim/sim-riscv.h` register-number constants.
- Risks/study notes: implementation is intentionally partial, with many unhandled instructions/extensions trapping to `SIGILL`; compressed-extension enablement is driven by `misa & 4`; CSR writes mostly treat registers as immutable except `fcsr` subfields; `initialize_env` fabricates a flat userspace stack in default memory and assumes `DEFAULT_MEM_SIZE` backing exists.

## `sources/binutils-gdb/sim/riscv/sim-main.h`
- Purpose: minimal RISC-V bridge header to shared sim base definitions.
- Important symbols/config: includes `sim-basics.h` and `sim-base.h`.
- Dependencies/integration: used by RISC-V sim sources for common simulator types.
- Risks/study notes: architecture-specific declarations live in `riscv-sim.h`, not here.

## `sources/binutils-gdb/sim/rl78/cpu.c`
- Purpose: RL78 CPU/register-bank model, reset initialization, condition evaluation, and trace-diff support.
- Important symbols/config: global mode flags (`verbose`, `trace`, `rl78_in_gdb`, `timer_enabled`, `rl78_g10_mode`, `g13_multiply`, `g14_multiply`); `RegBank`; `regbase_table` indexed by PSW bank bits; `init_cpu`; `get_reg`/`set_reg`; `condition_true`; trace helpers.
- Dependencies/integration: tightly coupled to `memory[]` from `mem.c` and RL78 SFR/register enums from `opcode/rl78.h`; stepping code in `rl78.c` uses these accessors extensively.
- Risks/study notes: register banks are memory-backed, so PSW bank changes alter register views implicitly; SP writes enforce even alignment and also mutate initialization tracking for stack regions; many globals make the simulator effectively singleton/stateful.

## `sources/binutils-gdb/sim/rl78/cpu.h`
- Purpose: public RL78 simulator core declarations and step-result ABI.
- Important symbols/config: scalar typedefs; `pc`; register access APIs; condition API; step-result encoding macros (`RL78_MAKE_*`, `RL78_*` predicates); tracing/timer/cycle globals.
- Dependencies/integration: shared across RL78 standalone, GDB adapter, memory, loader, tracing, and execution files.
- Risks/study notes: single global machine model rather than per-instance objects; longjmp-based exception flow is exposed via `decode_jmp_buf`.

## `sources/binutils-gdb/sim/rl78/gdb-if.c`
- Purpose: GNU sim/GDB adapter for the RL78 “minisim”.
- Important symbols/config: singleton `sim_state`; `sim_open` parses `g10/g13/g14` modes; `sim_load` and `sim_create_inferior` call `rl78_load`; memory/register fetch/store bridge functions; `sim_resume` loop around `decode_opcode`; `sim_do_command` supports `trace` and `verbose`.
- Dependencies/integration: relies on global-state subsystems (`cpu`, `mem`, `load`, `trace`) rather than per-CPU structures; maps RL78/newlib stop codes to GDB signals.
- Risks/study notes: only one simulator instance is supported; register sizing is simplistic (`PC` 4 bytes, everything else 1 byte); `sim_open` warns if kind is not debug but does not reject it; memory map command completion is stubbed.

## `sources/binutils-gdb/sim/rl78/load.c`
- Purpose: ELF program loader for RL78 simulator using program headers rather than sections.
- Important symbols/config: `rl78_load`; helper `xprintf`; `find_section_name_by_offset`; MCU mode selection from ELF `e_flags` (`E_FLAG_RL78_G10/G13/G14`); ROM bound tracking via `mem_rom_size`; start-PC fallback for S-records/zero entry.
- Dependencies/integration: uses BFD ELF APIs, `mem_put_blk`, `init_cpu`, and global mode flags from `cpu.c`; called by both GDB and standalone frontends.
- Risks/study notes: loader rejects images entering RAM/SFR space above `0xeffff`; manual CLI mode selection can be overridden by ELF flags unless flags are unrecognized; only loadable file contents are copied, no explicit BSS zero-fill logic is visible here.

## `sources/binutils-gdb/sim/rl78/load.h`
- Purpose: loader API declaration for RL78.
- Important symbols/config: `rl78_load(bfd *, host_callback *, const char * const)`.
- Dependencies/integration: included by RL78 GDB adapter, standalone runner, and tracing support.
- Risks/study notes: comment says “RX simulator”, likely stale copy text.

## `sources/binutils-gdb/sim/rl78/local.mk`
- Purpose: RL78 simulator build recipe.
- Important symbols/config: library consists of `load.o`, `mem.o`, `cpu.o`, `rl78.o`, `gdb-if.o`, `trace.o`; standalone runner links `main.o`.
- Dependencies/integration: standard sim build glue with `modules.c` override and `hw-config.h` dependency.
- Risks/study notes: no shared `sim-resume.o` because resume logic is custom in `gdb-if.c`.

## `sources/binutils-gdb/sim/rl78/main.c`
- Purpose: standalone RL78 simulator CLI.
- Important symbols/config: options `-t`, `-v`, `-d`, `-r`, `-M`, `-D`; `done()` prints clocks/count histogram; main loop either runs raw `decode_opcode` or trace/disassemble mode.
- Dependencies/integration: uses BFD loading, `rl78_load`, `sim_disasm_init`, and longjmp-based trap flow through `decode_jmp_buf`.
- Risks/study notes: MCU mode can be forced via `-M`; argv/program arguments after the binary name are not visibly passed into the simulated program; execution ends on RL78-specific step-result macros rather than generic sim engine services.

## `sources/binutils-gdb/sim/rl78/mem.c`
- Purpose: RL78 memory model, special-address/device emulation, mirror mapping, trace printing, and alignment/error traps.
- Important symbols/config: global `memory[MEM_SIZE]`, `initted[]`, ROM/RAM bounds, mirror configuration, special registers/peripherals (`SDR00`, `TS0`, `MDUC`, `MDAL`...); public accessors `mem_put_*`, `mem_get_*`, `mem_get_pc`, `sign_ext`.
- Dependencies/integration: used by CPU, loader, tracer, and executor; `decode_jmp_buf` is used for misalignment/break-style traps; interacts with timing globals from `rl78.c`.
- Risks/study notes: several hardware behaviors are hardcoded, especially G13 multiply/divide and timer TM00; `mem_get_si` appears suspicious because the top byte uses `address + 2` again rather than `+ 3`; code optionally contains disabled uninitialized-read diagnostics; mirrored ROM reads add cycle penalties.

## `sources/binutils-gdb/sim/rl78/mem.h`
- Purpose: RL78 memory API.
- Important symbols/config: `MEM_SIZE 0x100000`; raw `memory[]` exposure; read/write helpers for 8/16/24/32-bit values and blocks; mirror/RAM/ROM sizing APIs.
- Dependencies/integration: consumed throughout RL78 simulator.
- Risks/study notes: exposing raw `memory[]` couples higher layers to implementation details.

## `sources/binutils-gdb/sim/rl78/rl78.c`
- Purpose: RL78 instruction semantics and execution loop for the standalone/minisim core.
- Important symbols/config: `decode_jmp_buf`; operand fetch/store helpers `get_op`/`put_op`; flag logic `op_flags`; timer accounting (`counts_per_insn`, `pending_clocks`, `total_clocks`, `process_clock_tick`); `decode_opcode` switch over `RLO_*` operation IDs.
- Dependencies/integration: decodes via `rl78_decode_opcode` from opcode library, uses `cpu.c` register API and `mem.c` accessors, and drives trace/disassembly side effects.
- Risks/study notes: semantics coverage is selective, not a full ISA model in this snippet; timing is partly hand-annotated with `CLOCKS`; wild jumps are trapped; `STOP` has unreachable second `DO_RETURN`; several paths depend on global mode flags for ISA selection and multiply support.

## `sources/binutils-gdb/sim/rl78/trace.c`
- Purpose: RL78 source/disassembly tracing subsystem.
- Important symbols/config: BFD/disassembler setup in `sim_get_current_source_location`; source file cache via `Files`; symbol filtering/sorting; `sim_disasm_one` prints source lines, symbol labels, opcode bytes, and disassembly.
- Dependencies/integration: uses BFD symbol/line APIs, target disassemblers (`print_insn_rl78*` variants), and current `pc`/memory accessors.
- Risks/study notes: file lookup strips leading path components until a host file is found, which is convenient but potentially ambiguous; uses global cached state and stdout formatting heavily.

## `sources/binutils-gdb/sim/rl78/trace.h`
- Purpose: RL78 tracing/disassembly API declarations.
- Important symbols/config: `sim_disasm_init`, `sim_disasm_one`, `sim_get_current_source_location`.
- Dependencies/integration: included by RL78 GDB and standalone frontends.
- Risks/study notes: thin header; implementation side owns all global caches.

## `sources/binutils-gdb/sim/rx/acinclude.m4`
- Purpose: configure-time option for RX cycle-accurate simulation.
- Important symbols/config: `--disable-sim-rx-cycle-accurate` controls `SIM_RX_CYCLE_ACCURATE_FLAGS="-DCYCLE_ACCURATE"`; default is enabled.
- Dependencies/integration: substituted into `sim/rx/local.mk` CPP flags.
- Risks/study notes: compile-time switch materially changes structures and behavior guarded by `#ifdef CYCLE_ACCURATE`.

## `sources/binutils-gdb/sim/rx/cpu.h`
- Purpose: primary RX CPU/register ABI header.
- Important symbols/config: `regs_type` with GPRs, control registers, accumulator, and cycle-accurate extras; register index macros (`sp`, `pc`, `psw`, etc.); PSW/FPSW bit definitions; step-result encoding macros; global execution/decoder declarations.
- Dependencies/integration: shared by nearly every RX source; `regs` is global machine state.
- Risks/study notes: singleton design with many extern globals; cycle-accurate fields exist only under `CYCLE_ACCURATE`, so binary/layout assumptions must respect build flags.

## `sources/binutils-gdb/sim/rx/err.c`
- Purpose: execution-error policy engine for RX memory/runtime faults.
- Important symbols/config: per-error action table `ee_actions`; default-mode initializers for standalone/debugger; `execution_error` dispatch; `last_error` tracking; override behavior for unwritten-byte reads and corrupt-stack warnings.
- Dependencies/integration: called mainly from `mem.c`, queried/reset by GDB adapter and standalone runner.
- Risks/study notes: “debugger” mode does not itself stop execution here; it records `last_error` and relies on higher-level polling; one prototype mismatch exists in header (`execution_error_error_all` vs implemented `execution_error_ignore_all`/`warn_all`).

## `sources/binutils-gdb/sim/rx/err.h`
- Purpose: RX execution-error enums and API declarations.
- Important symbols/config: error kinds (`READ_UNWRITTEN_PAGES`, `READ_UNWRITTEN_BYTES`, `NULL_POINTER_DEREFERENCE`, `CORRUPT_STACK`) and actions (`EXIT`, `WARN`, `IGNORE`, `DEBUG`).
- Dependencies/integration: consumed by RX memory, GDB adapter, and standalone CLI.
- Risks/study notes: declaration `execution_error_error_all` appears to be a typo/stale symbol; callers in visible files use other APIs.

## `sources/binutils-gdb/sim/rx/fpu.c`
- Purpose: software emulation of RX single-precision floating-point operations and conversions.
- Important symbols/config: FP classification and decomposition (`FP_Parts`, `fp_explode`, `fp_implode`); FPSW exception propagation `fp_raise`; operation helpers `rxfp_add/sub/mul/div/cmp`; integer conversions `rxfp_ftoi`/`rxfp_itof`; special-case tables for IEEE-style exceptional operands.
- Dependencies/integration: reads/writes `regs.r_fpsw` flags from global RX CPU state; exposed through `fpu.h` for instruction semantics elsewhere.
- Risks/study notes: host `double` bit layout is asserted at runtime, so portability assumes IEEE-754 binary64; denormal handling is simplified by `FPSWBITS_DN`; exception tables are central to correctness and worth studying before changing arithmetic behavior.

## `sources/binutils-gdb/sim/rx/fpu.h`
- Purpose: public API for RX FPU emulation.
- Important symbols/config: `fp_t` typedef and arithmetic/comparison/conversion prototypes.
- Dependencies/integration: included by RX instruction semantics code outside this manifest subset.
- Risks/study notes: interface is scalar and stateful through global `regs`, not pure-functional from a simulator-design perspective.

## `sources/binutils-gdb/sim/rx/gdb-if.c`
- Purpose: GNU sim/GDB adapter for RX minisim.
- Important symbols/config: singleton `sim_state`; `sim_open` initializes memory/registers and debugger error policy; `build_swap_list` tracks code sections needing extra word swap in big-endian mode; `sim_load`/`sim_create_inferior`; memory/register bridge routines; `sim_resume`; `sim_do_command`.
- Dependencies/integration: depends on `rx_load`, `mem`, `cpu`, `syscalls`, `trace`, and `err`; big-endian instruction/data asymmetry is handled jointly with loader comments and memory read/write XOR-swaps.
- Risks/study notes: only one instance is supported; memory accesses at address 0 short-read rather than fault in `sim_read`; error stops are inferred from `execution_error_get_last_error`; register fetch/store code is large and hand-mapped, so omissions are easy.

## `sources/binutils-gdb/sim/rx/load.c`
- Purpose: RX ELF loader using program headers and preserving special code-section byte ordering semantics.
- Important symbols/config: `rx_big_endian = bfd_big_endian(prog)`; `rx_load`; `xprintf`; `find_section_name_by_offset`; start-PC fallback from reset vector `0xfffffffc` for S-record/zero-entry images; `reset_decoder`.
- Dependencies/integration: uses BFD ELF program-header APIs and `mem_put_blk`; GDB adapter separately builds swap metadata for code sections.
- Risks/study notes: loader comment is critical: code bytes in big-endian mode are already pre-swapped in ELF, so later decoder/disassembler reads must compensate; `highest_addr_loaded` is tracked but not used further in visible code.

## `sources/binutils-gdb/sim/rx/load.h`
- Purpose: RX loader interface.
- Important symbols/config: `rx_set_mach`, `rx_load`, `default_machine` declaration.
- Dependencies/integration: included by RX GDB/standalone frontends and trace/machine-selection code elsewhere.
- Risks/study notes: header has no include guard in the visible snippet.

## `sources/binutils-gdb/sim/rx/local.mk`
- Purpose: RX simulator build recipe.
- Important symbols/config: `AM_CPPFLAGS_%C% = $(SIM_RX_CYCLE_ACCURATE_FLAGS)`; library includes FPU, loader, memory, misc, registers, core RX semantics, syscalls, trace, GDB adapter, and error engine; installs `%D%/README.txt` as docs.
- Dependencies/integration: configure-substituted cycle-accurate flag changes compiled behavior and struct layout.
- Risks/study notes: standalone runner uses `main.o`, distinct from the GDB adapter path.

## `sources/binutils-gdb/sim/rx/main.c`
- Purpose: standalone RX simulator CLI with execution-error policy controls.
- Important symbols/config: options `-t`, `-v`, `-d`, `-E`, `-e`, `-w`, `-i`, plus long `--exit/warn/ignore-*` options generated via `ACT(...)`; `done()` prints memory/stack/pipeline stats when verbose.
- Dependencies/integration: uses `execution_error_*`, `rx_load`, `sim_disasm_init`, and decoder longjmp flow through `decode_jmp_buf`.
- Risks/study notes: `-E` intentionally stops sim-arg parsing so remaining args belong to the simulated program; actual argv propagation into guest code is not visible here; defaults to exiting on execution errors unless overridden.

## `sources/binutils-gdb/sim/rx/mem.c`
- Purpose: paged sparse memory system for RX with access accounting, content tagging, decode-cache invalidation, device hooks, and execution-error generation.
- Important symbols/config: two-level page tables `pt`/`ptr`/`ptdc`; `rx_mem_ptr`; content types (`MC_UNINIT`, `MC_DATA`, `MC_PUSHED_PC`); counters `mem_counters`; special MMIO handling for LEDs, SCI output, TPU counters; public typed accessors and stats APIs.
- Dependencies/integration: central dependency for loader, decoder, GDB adapter, tracing, and system-call/runtime logic; faults route through `execution_error`; big-endian code/data handling is coordinated with `rx_big_endian`.
- Risks/study notes: null-pointer dereference and unwritten-page/byte detection are explicit; writes invalidate per-address decode cache entries; reserved-address accesses call `generate_access_exception`; tracing nests via `tpr`; this file is a major correctness hotspot.

## `sources/binutils-gdb/sim/rx/mem.h`
- Purpose: RX memory subsystem API and content-type definitions.
- Important symbols/config: `enum mem_content_type`, `enum mem_ptr_action`, `PAGE_BITS/PAGE_SIZE`, raw page-pointer accessor `rx_mem_ptr`, typed load/store helpers, stats APIs, content-tag APIs.
- Dependencies/integration: used across RX simulator; decode cache type references `RX_Opcode_Decoded` under conditional compilation.
- Risks/study notes: no include guard visible; page-pointer contract warns returned pointer is only valid within a page.

## `sources/binutils-gdb/sim/rx/misc.c`
- Purpose: small RX utility helpers.
- Important symbols/config: `bcd2int`, `int2bcd`, and rotating-buffer formatter `comma`.
- Dependencies/integration: used by stats/reporting and potentially BCD instruction support elsewhere.
- Risks/study notes: `comma` uses static ring buffers, so results are not thread-safe but fine for this singleton simulator.

## `sources/binutils-gdb/sim/rx/misc.h`
- Purpose: declarations for RX miscellaneous helpers.
- Important symbols/config: prototypes for BCD conversions and `comma`.
- Dependencies/integration: lightweight include for reporting/utility consumers.
- Risks/study notes: no include guard visible in snippet.
