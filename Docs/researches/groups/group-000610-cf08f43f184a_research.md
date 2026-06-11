## `sources/binutils-gdb/sim/erc32/erc32.c`
- Purpose: models ERC32 board/control-space hardware for SIS: MEC register block, ROM/RAM backing stores, UARTs, watchdog, RTC/GPT timers, interrupt posting/acknowledge, boot-time memory sizing, and raw memory access paths (`memory_iread`, `memory_read`, `memory_write`, `sis_memory_{read,write}`).
- Important symbols/config: MEC register/bitfield constants; global device state (`mec_*`, timer state, `uart_stat_reg`, ROM/RAM arrays); `FAST_UART` and `_WIN32` change UART behavior materially; `sparclite_board`, `rom8`, `wrp`, `uben` alter RAM map, ROM timing, ROM writeability, and UART port routing.
- Dependencies/integration: called by both simulator frontends through `init_sim`, `reset`, `sim_halt`, `exit_sim`; relies on `event`, `set_int`, `now`, `wait_for_irq`, `sys_reset`, `sys_halt`, `bfd_load`, and global CPU state `sregs`; provides the memory/device side that `exec.c` instruction execution drives.
- Risks: heavy global mutable state means one simulator instance only; `SIM_LOAD` filename accumulation has no visible bounds check; several host-side behaviors are approximate rather than hardware-accurate; `get_mem_ptr`/raw memory helpers bypass protection checks; GPT scaler read path visibly tests `rtc_enabled`, which is worth verifying.
- Study notes: ASI `0xb` is required for MEC writes/UART device access; write-protection logic combines segment hit tests with `mem_blockprot`; `boot_init` hardcodes a 1 MB ROM / 4 MB RAM reset profile and also enables power-down mode.

## `sources/binutils-gdb/sim/erc32/exec.c`
- Purpose: core SPARC/ERC32 instruction decoder/executor, including integer ALU ops, control flow, load/store semantics, trap generation, interrupt acceptance, register-window effects, and FPU instruction execution/timing.
- Important symbols/config: large opcode constant table (`ADD`, `LD`, `JMPL`, `FADDs`, etc.), PSR/FSR bit macros, trap codes, timing constants (`T_LD`, `T_STD`, `TRAP_C`), plus helpers like `add_cc`, `sub_cc`, `mul64`, `div64`, `dispatch_instruction`, `fpexec`, `execute_trap`, `check_interrupts`, `chk_asi`.
- Dependencies/integration: depends on `memory_read`, `memory_write`, `memory_iread`, `set_fsr`, `get_accex`, `clear_accex`, `ebase.simtime`, `irqarr`, and global flags like `sparclite`, `ift`, `nfp`; it is the CPU-semantics half paired with `erc32.c`’s device/memory model.
- Risks: decode is table-and-switch heavy with many magic constants, so ISA corner cases are easy to regress; host endianness handling for double FP values is manual; `div64` assumes `long long` support; latency/interlock modeling is intentionally approximate rather than a full pipeline model.
- Study notes: instruction classes are split by top-level `op`; load-delay tracking uses `ildreg`/`ildtime`; FPU hazards use `ftime`/`ltime`/`fhold`; trap entry rewrites PSR/TBR and saves `%pc/%npc` into the next window.

## `sources/binutils-gdb/sim/erc32/float.c`
- Purpose: bridges the simulated SPARC FPU status model to the host FPU environment.
- Important symbols/config: `get_accex` maps host `fenv.h` exception bits into SPARC accrued-exception bits; `clear_accex` clears host exception state; `set_fsr` maps SPARC rounding mode bits to `fesetround`.
- Dependencies/integration: used by `exec.c` and register-setting paths to keep host floating-point execution aligned with simulated FSR behavior.
- Risks: uses process-global host floating-point environment, so it is not thread-safe and may interact badly with unrelated host code; there is no error handling around `fesetround`.
- Study notes: this file does not emulate FP math itself; it only reads/clears host exception state and configures rounding.

## `sources/binutils-gdb/sim/erc32/func.c`
- Purpose: holds much of the standalone simulator’s shared runtime state and utility layer: global `sregs`/`ebase`, command interpreter, batch execution, register accessors, stats, disassembly/memory display, event queue, breakpoint support, reset helpers, signal hooks, and BFD-based image loading.
- Important symbols/config: `exec_cmd`, `set_regi`/`get_regi`, `reset_all`, `sys_reset`, `sys_halt`, `event`, `advance_time`, `wait_for_irq`, `bfd_load`; global knobs like `sis_verbose`, `sparclite`, `wrp`, `rom8`, `uben`, `uart_dev*`; `ERRINJ` gates error-injection support.
- Dependencies/integration: depends on `dis-asm`, `bfd`, `libiberty`, `sim-config.h`, `sis_memory_{read,write}`, and the core execution/device APIs; both the CLI and GDB interface reuse this state and these helpers.
- Risks: command parsing is ad hoc (`strtok`, `system`, unchecked breakpoint growth); `advance_time` dereferences `ebase.eq.nxt` before the null check in its loop condition, which is a visible safety hazard; loader code does not visibly close BFD handles; many routines mutate global singleton state directly.
- Study notes: `bfd_load` writes bytes through `sis_memory_write ((section_address + i) ^ EBT, ...)`, so target endianness is normalized at load time; event scheduling is a sorted linked list backed by a fixed free list (`MAX_EVENTS`).

## `sources/binutils-gdb/sim/erc32/help.c`
- Purpose: prints standalone SIS usage and interactive command help.
- Important symbols/config: `usage()` for process options and `gen_help()` for REPL commands; `ERRINJ` conditionally exposes the `error` command.
- Dependencies/integration: invoked from `sis.c` and `func.c` command handling.
- Risks: help text can drift from actual parser behavior; some abbreviations in help (`deb`, `hist`) depend on prefix matching in `exec_cmd`, not exact command strings.
- Study notes: useful as a quick map of the supported standalone commands, but the parser in `func.c` is the real source of truth.

## `sources/binutils-gdb/sim/erc32/interf.c`
- Purpose: GDB-facing simulator adapter for ERC32/SIS, wrapping the core CPU/device model in the generic `sim/sim.h` interface.
- Important symbols/config: debugger `run_sim`, `sim_open`, `sim_close`, `sim_load`, `sim_create_inferior`, register/memory adapters, `sim_stop_reason`, and `flush_windows`; `sis_gdb_break` toggles special handling of the `ta 1`-style software breakpoint instruction `0x91d02001`.
- Dependencies/integration: depends on GDB/sim callback APIs, plus nearly all SIS core helpers from `sis.h`; uses `host_callback` for output and `gdb/signals.h` for stop mapping.
- Risks: this duplicates a second execution loop separate from `sis.c`, so behavior can drift; `flush_windows` mutates target memory/register state to aid GDB backtraces; `sim_fetch_register` returns `-1` rather than the requested length; command-line parsing is permissive and mostly side-effect driven.
- Study notes: `sim_write`/`sim_read` operate byte-by-byte and xor addresses with `EBT`, matching the standalone loader/display code’s endianness conventions.

## `sources/binutils-gdb/sim/erc32/local.mk`
- Purpose: build/install rules for the ERC32 simulator variant.
- Important symbols/config: adds `READLINE_CFLAGS`; unconditionally adds `-DFAST_UART`; links `erc32.o`, `exec.o`, `float.o`, `func.o`, `help.o`, `interf.o` into `%D%/libsim.a`; builds both standalone `run` and `sis` aliases.
- Dependencies/integration: plugs this simulator into the shared `sim/Makefile.am` framework and common simulator objects.
- Risks: `FAST_UART` is a semantic choice, not just a performance tweak, and it changes UART timing/interrupt behavior relative to the slower path in `erc32.c`.
- Study notes: `%D%/modules.o` is explicitly overridden to avoid accidentally pulling the common `modules.c`.

## `sources/binutils-gdb/sim/erc32/sis.c`
- Purpose: standalone SIS executable entry point and interactive execution loop.
- Important symbols/config: its own `run_sim` loop, `main`, readline/history integration, CLI option parsing (`-c`, `-freq`, `-sparclite`, UART/device flags, etc.), and status reporting around `exec_cmd`.
- Dependencies/integration: reuses global state and helpers from `func.c`, `erc32.c`, and `exec.c`; uses GNU readline for command history/editing.
- Risks: this maintains a second execution loop distinct from `interf.c`; only the last non-option filename is kept in `lfile`; some startup/reporting paths are standalone-only and can diverge from the GDB adapter.
- Study notes: disassembly/history/breakpoint checks are only enabled when needed (`deb` flag), so standalone tracing overhead is conditional.

## `sources/binutils-gdb/sim/erc32/sis.h`
- Purpose: central shared header for the ERC32 simulator implementation.
- Important symbols/config: endianness macros (`HOST_{BIG,LITTLE}_ENDIAN`, `EBT`), simulator result codes, and the core state structs `pstate`, `evcell`, `estate`, and `irqcell`; declares the public cross-file API used by both frontends and the execution/device code.
- Dependencies/integration: pulls in sim callback/core headers, `sim-config.h`, `stdint.h`, and `dis-asm.h`; all ERC32 `.c` files depend on it.
- Risks: `struct pstate` mixes architectural state with timing/statistics/front-end bookkeeping, so callers must initialize it carefully; FP aliasing fields (`fs`, `fdp`, `fsi`) depend on `init_regs` setting the right pointers for host endianness.
- Study notes: `BPT_MAX`, `MAX_EVENTS`, and `FPUQN` are fixed-size design limits that shape breakpoint/event/FPU queue behavior across the whole simulator.

## `sources/binutils-gdb/sim/example-synacor/example-synacor-sim.h`
- Purpose: target-specific CPU payload definition for the example Synacor simulator.
- Important symbols/config: `struct example_sim_cpu` with 8 registers, a program counter, and an out-of-band stack pointer; `EXAMPLE_SIM_CPU(cpu)` casts `CPU_ARCH_DATA`.
- Dependencies/integration: included by the Synacor interpreter/glue to access per-CPU state stored in the generic simulator core.
- Risks: the stack pointer is explicitly outside the 16-bit guest address space by convention, so any code touching it must preserve that assumption.
- Study notes: only two target hooks are exposed here: `step_once` and `initialize_cpu`.

## `sources/binutils-gdb/sim/example-synacor/interp.c`
- Purpose: generic simulator-framework glue for the Synacor example target.
- Important symbols/config: `sim_engine_run` executes `step_once` in a loop and pumps simulator events; `sim_open` allocates state, parses options, configures default little-endian/strict-alignment behavior, initializes CPUs, and ensures a default memory map; `sim_create_inferior` sets PC/argv/env.
- Dependencies/integration: uses the shared GNU sim core (`sim_state_alloc`, `sim_parse_args`, `sim_config`, `sim_events_*`, `sim_do_commandf`, etc.) and delegates ISA behavior to `step_once`.
- Risks: intentionally minimal example code ignores multi-CPU arguments and assumes CPU 0; default memory allocation at address 4 preserves an unmapped-zero possibility but is policy, not ISA.
- Study notes: this file shows the “new style” simulator integration pattern, which contrasts sharply with the older hand-rolled ERC32 frontend.

## `sources/binutils-gdb/sim/example-synacor/local.mk`
- Purpose: build rules for the example Synacor simulator.
- Important symbols/config: links common simulator objects, configured device objects, and target sources (`interp.o`, `sim-main.o`, `sim-resume.o`) into `%D%/libsim.a`, plus a standalone `run` binary via `nrun.o`.
- Dependencies/integration: fully uses the generic simulator build framework rather than the older standalone SIS pattern.
- Risks: build composition is heavily driven by shared variables like `SIM_NEW_COMMON_OBJS` and `SIM_HW_DEVICES`, so target behavior depends on framework configuration outside this file.
- Study notes: unlike ERC32, there is no separate `sis` alias or readline dependency here.

## `sources/binutils-gdb/sim/example-synacor/sim-main.c`
- Purpose: full instruction interpreter for the example Synacor ISA, plus CPU init and PC access hooks.
- Important symbols/config: helpers `register_num` and `interp_num` decode the ISA’s literal/register encoding; `step_once` implements opcodes `0..21`; `initialize_cpu` resets registers and places the synthetic stack at `0x80000`; `pc_get`/`pc_set` bind into the sim core.
- Dependencies/integration: uses sim-core memory APIs, trace macros, simulator I/O helpers, and `sim_engine_halt`; is driven by `interp.c`’s run loop.
- Risks: several ISA errors described in comments are not fully guarded in code (e.g. visible lack of explicit empty-stack checks for `POP`/`RET`, and `%` division by zero paths are unchecked); behavior is acceptable for an example but not hardened.
- Study notes: guest addresses are stored as 16-bit words and shifted left by one when used as byte addresses; input `'Q'` is a simulator convenience escape, not an ISA feature.

## `sources/binutils-gdb/sim/example-synacor/sim-main.h`
- Purpose: thin target-local umbrella header for the Synacor example.
- Important symbols/config: only includes `sim-basics.h` and `sim-base.h`.
- Dependencies/integration: used by `interp.c` and `sim-main.c` to pull in core simulator definitions.
- Risks: none visible beyond being intentionally minimal.
- Study notes: this file exists mainly to match simulator framework conventions.

## `sources/binutils-gdb/sim/frv/acinclude.m4`
- Purpose: Autoconf fragment adding an FR-V-specific configure switch for trap-dump behavior.
- Important symbols/config: `--enable-sim-frv-trapdump` sets `SIM_FRV_TRAPDUMP_FLAGS` to `-DTRAPDUMP=1` or `0` and exports it with `AC_SUBST`.
- Dependencies/integration: included into `sim/configure`, so names are explicitly namespaced for FR-V.
- Risks: the error message text references `--enable-sim-trapdump` rather than the FR-V-specific flag name, which can confuse configure-time debugging.
- Study notes: this is build-time behavior injection only; no runtime logic appears here.

## `sources/binutils-gdb/sim/frv/arch.c`
- Purpose: machine-generated registry of FR-V machine descriptions exposed to the simulator core.
- Important symbols/config: `frv_sim_machs[]` lists `frv_mach`, `fr550_mach`, `fr500_mach`, `tomcat_mach`, `fr400_mach`, `fr450_mach`, and `simple_mach`, terminated by `0`.
- Dependencies/integration: depends on `sim-main.h` and `bfd.h`; consumed by higher-level FR-V simulator initialization.
- Risks: all entries are gated by `HAVE_CPU_FRVBF`, so model availability is all-or-nothing at this compilation layer.
- Study notes: marked machine-generated with CGEN, so edits should happen in generation inputs, not this file.

## `sources/binutils-gdb/sim/frv/arch.h`
- Purpose: machine-generated FR-V architectural metadata and compile-time enums.
- Important symbols/config: target endianness (`TARGET_BIG_ENDIAN`), type aliases (`WI`, `UWI`, `AI`, `IAI`), `MODEL_TYPE` enum, and a very large `UNIT_TYPE` enum describing execution/resource units across FR-V variants.
- Dependencies/integration: shared by generated FR-V simulator code that needs model/unit identifiers.
- Risks: `MAX_UNITS` is defined as `1`, which is easy to misread alongside the large `UNIT_TYPE` enum; it likely refers to another abstraction, so code must not conflate the two.
- Study notes: also CGEN-generated; treat as derived ABI/config data, not hand-maintained logic.

## `sources/binutils-gdb/sim/frv/cache.c`
- Purpose: substantial FR-V cache model implementing both immediate and cycle-accurate cache behavior, including set/way/tag storage, LRU replacement, line locking, preload/invalidate/flush, write-through vs copy-back behavior, return buffers, WAR/ARS staging, and dual cache pipelines.
- Important symbols/config: `frv_cache_init`, `frv_cache_reconfigure`, `frv_cache_{read,write,preload,unlock,invalidate}`, request APIs (`frv_cache_request_*`), `frv_cache_run`; helpers like `non_cache_access`, `get_tag`, `find_or_retrieve_cache_line`, `address_interference`, and arbitration/pipeline movement routines.
- Dependencies/integration: depends on FR-V CPU register macros (`GET_HSR0`, `GET_IHSR8`, etc.), simulator core memory/profiling APIs, `cache.h`, and machine type from `STATE_ARCHITECTURE(sd)->mach`; this is a reusable microarchitectural subsystem, not just an ISA decoder helper.
- Risks: very stateful and subtle; several latency-return paths are still marked “TODO” and currently return fixed values; linked-list/free-chain management is manual; correctness depends on many policy branches around locked lines, non-cache regions, and copy-back/write-through mode.
- Study notes: machine type materially changes default cache geometry and RAM/non-cache windows; passive reads intentionally preserve hit/miss statistics; WAR/ARS logic is the key path to understand for the cycle-accurate mode.

## `sources/binutils-gdb/sim/frv/cache.h`
- Purpose: public type/macro/API definition for the FR-V cache subsystem.
- Important symbols/config: request-kind enums, `FRV_CACHE_REQUEST`, pipeline/status structs, `FRV_CACHE_TAG`, `FRV_CACHE`, helper macros (`CACHE_TAG`, `CACHE_ADDRESS_TAG`, `CACHE_RETURN_DATA`, `DATA_CROSSES_CACHE_LINE`), and prototypes for both immediate and cycle-accurate cache APIs.
- Dependencies/integration: assumes GNU sim scalar types (`SI`, `USI`, `SIM_CPU`) and target/host endian conversion macros (`T2H_*`).
- Risks: macros assume power-of-two cache dimensions and may evaluate arguments more than once; callers must respect cache-line alignment and buffer-validity contracts.
- Study notes: the header cleanly separates synchronous cache operations from queued/pipelined request APIs.

## `sources/binutils-gdb/sim/frv/cpu.c`
- Purpose: machine-generated accessor layer for FR-V CPU architectural fields.
- Important symbols/config: long series of `frvbf_h_*_{get,set}` functions covering PC/PSR/TBR pieces, general registers, FP registers, control/special registers, accumulators, and condition-code groups.
- Dependencies/integration: depends on generated CGEN macros like `CPU(...)`, `GET_H_*`, and `SET_H_*`; used by generated semantic code to manipulate CPU state through stable helper names.
- Risks: boilerplate volume makes manual auditing difficult; side effects are hidden in underlying macros, and not all setters are simple assignments (`frvbf_h_psr_s_set` delegates to `SET_H_PSR_S` rather than direct store).
- Study notes: this is generated glue, so it is best read as API surface over the underlying `SIM_CPU` state rather than as hand-written logic.
