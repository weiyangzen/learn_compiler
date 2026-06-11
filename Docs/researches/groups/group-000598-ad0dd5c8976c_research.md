## `sources/binutils-gdb/sim/bpf/bpf-sim.c`
- Purpose: hand-written eBPF simulator core for GDB/binutils `sim`, modeling 11 64-bit GPRs plus `bpf_pc`, decoding opcodes via `opcode/bpf.h`, and executing a large switch over `enum bpf_insn_id`.
- Important symbols/config: global architectural state `bpf_pc`, `bpf_regs[11]`; memory helpers `bpf_read_u{8,16,32,64}` / `bpf_write_u*`; CLI options `--bpf-set-program`, `--bpf-list-programs`, `--bpf-verify-program`, `--skb-data-offset`; decode struct `struct bpf_insn`; entry points `sim_open`, `sim_create_inferior`, `sim_engine_run`.
- Dependencies/integration: leans on generic sim core for memory (`sim_core_read_unaligned_*`), lifecycle/options (`sim_*` APIs), tracing (`trace_printf`), halt/signals (`sim_engine_halt`), and BFD/opcode helpers (`bpf_match_insn`, `bpf_extract_*`). It plugs PC/register accessors into `SIM_CPU`.
- Risks: architectural state is file-global rather than per-CPU; many TODO/XXX gaps remain (verifier, program-section start selection, pseudo-call stack handling, helper coverage, program listing); some format handling in `bpf_trace_printk` uses `assert(0)` on unsupported specifiers; endian branches in `bpf_read_u16/u32/u64` currently return the same conversion in both arms; `sim_open` references `STATE_CPU (sd, i)` before `i` is defined.
- Study notes: this is a minimal interpreter, not CGEN-generated. Compare its direct loop in `sim_engine_run` with generic CGEN runners in `sim/common` to see what framework pieces a non-CGEN target can bypass.

## `sources/binutils-gdb/sim/bpf/bpf-sim.h`
- Purpose: target-private simulator state header.
- Important symbols/config: defines empty `struct bpf_sim_state` and accessor macro `BPF_SIM_STATE(sd)`.
- Dependencies/integration: intended to hang BPF-specific per-simulator data off `STATE_ARCH_DATA(sd)` allocated by `sim_state_alloc_extra`.
- Risks: struct is empty, so current BPF implementation stores real machine state in globals instead of simulator state; that limits extensibility and multi-instance safety.
- Study notes: likely a placeholder for future migration away from file-scope globals.

## `sources/binutils-gdb/sim/bpf/local.mk`
- Purpose: Automake fragment wiring the BPF simulator library and `run` test binary into the build.
- Important symbols/config: builds `%D%/libsim.a` from `bpf-sim.o`, common simulator objects, generated device objects `dv-*.o`, and `sim-resume.o`; adds `%D%/run` linked with `nrun.o`.
- Dependencies/integration: pulls in shared simulator sources via `$(common_libcommon_a_SOURCES)` and `$(SIM_NEW_COMMON_OBJS)`; depends on generated `hw-config.h`.
- Risks: comment notes wildcard override to avoid incorrect reuse of `common/modules.c`; build correctness depends on generated/common object lists outside this file.
- Study notes: this shows BPF is using the generic sim infrastructure rather than a standalone executable.

## `sources/binutils-gdb/sim/bpf/sim-main.h`
- Purpose: minimal BPF simulator umbrella header.
- Important symbols/config: only includes `sim-basics.h` and `sim-base.h`.
- Dependencies/integration: provides the conventional per-target `sim-main.h` include point expected by simulator sources.
- Risks: no BPF-specific declarations here, so target code depends directly on other headers for most functionality.
- Study notes: intentionally thin compared with CGEN targets whose `sim-main.h` often layers more generated state.

## `sources/binutils-gdb/sim/bpf/traps.c`
- Purpose: invalid-instruction trap hook for the BPF target.
- Important symbols/config: defines `WANT_CPU bpfbf` / `WANT_CPU_BPFBF`; implements `sim_engine_invalid_insn`.
- Dependencies/integration: used by generated decode paths or generic engine logic expecting a target-supplied invalid-insn handler.
- Risks: handler unconditionally `abort()`s; comment explains returning `0` would loop forever because caller reuses the returned PC.
- Study notes: for BPF, invalid decode is treated as fatal internal failure rather than a guest-visible signal.

## `sources/binutils-gdb/sim/common/callback.c`
- Purpose: default host callback layer abstracting file I/O, pipes, errno/signal/syscall mapping, and host utility services for simulators.
- Important symbols/config: `host_callback default_callback`; FD helpers `fdbad`, `fdmap`; OS wrappers `os_open/read/write/close/...`; mapping helpers `cb_target_to_host_*`, `cb_host_to_target_*`; target stat marshaling via `cb_host_to_target_stat`.
- Dependencies/integration: sits below simulator syscall emulation and above host libc; uses externally supplied mapping tables `cb_init_*_map`; pipe notifications delegate through callback hooks `pipe_empty` / `pipe_nonempty`.
- Risks: several unfinished paths (`cb_read_target_syscall_maps` returns `CB_RC_NO_MEM`; some comments note FIXME/wip); pipe buffering is purely in-memory and capped heuristically; shutdown/init logic is intricate and easy to break if FD invariants change.
- Study notes: this is shared simulator infrastructure, not BPF-specific. It is central when a simulated target proxies OS-like behavior through the host.

## `sources/binutils-gdb/sim/common/cgen-accfp.c`
- Purpose: installs “accurate” floating-point operations for CGEN simulators using the shared `sim_fpu` library instead of native host FP shortcuts.
- Important symbols/config: per-mode wrappers like `addsf`, `divdf`, `cmpsf`, conversions like `floatsisf`, `fixdfdi`; initializer `cgen_init_accurate_fpu`.
- Dependencies/integration: depends on `sim_fpu_*` encode/decode/arith APIs and fills a dynamically allocated `CGEN_FP_OPS` vtable in `CGEN_FPU`.
- Risks: comment admits a small leak because the allocated ops table is not freed by `sim_close`; some declared operations in `CGEN_FP_OPS` are left unset here.
- Study notes: this file is the concrete backend behind the abstract FP hooks declared in `cgen-fpu.h`.

## `sources/binutils-gdb/sim/common/cgen-cpu.h`
- Purpose: defines the CGEN-owned per-CPU extension embedded inside `SIM_CPU`.
- Important symbols/config: `typedef struct { ... } CGEN_CPU`; major fields include run state, instruction count, fast/full engine function pointers, `CPU_SCACHE`, IDESC tables, `CGEN_CPU_DESC`, `CGEN_FPU`, disassembler, and write queue.
- Dependencies/integration: this is the hub tying together engine, decode tables, scache, profiling, disassembly, and FP support for generated simulators.
- Risks: layout stability matters because target-specific `SIM_CPU` allocations depend on this embedded struct; several members are initialized lazily.
- Study notes: most `CPU_*` macros used across `sim/common/cgen-*` expand into this structure.

## `sources/binutils-gdb/sim/common/cgen-defs.h`
- Purpose: core CGEN simulator type/ABI glue shared before machine-generated headers are available.
- Important symbols/config: forward declarations for `ARGBUF`, `SCACHE`, `PAREXEC`, `IDESC`; semantic types `SEM_ARG`, `SEM_PC`, `SEM_BRANCH_TYPE`; computed-goto portability macros `SWITCH/CASE/BREAK`; virtual-insn declarations.
- Dependencies/integration: bridges generic simulator headers, target typedefs like `IADDR`, and later generated decode/semantic code.
- Risks: many macros encode engine strategy decisions at compile time; misuse can silently break generated code assumptions.
- Study notes: if CGEN-generated sources are hard to read, this file explains the shared vocabulary.

## `sources/binutils-gdb/sim/common/cgen-engine.h`
- Purpose: macro-heavy engine contract for CGEN-generated semantics, covering extraction, semantic function types, branch control, and descriptor layout.
- Important symbols/config: extraction macros `EXTRACT_*`; `SEMANTIC_FN`; semantic dispatch union `union sem`; branch macros `SEM_BRANCH_*`; runtime descriptor `struct idesc`.
- Dependencies/integration: consumed by generated decode/semantics and by runtime main loops; behavior varies with compile-time knobs like `WITH_SCACHE`, `WITH_SEM_SWITCH_*`, `WITH_PARALLEL_*`.
- Risks: correctness is highly configuration-sensitive; many code paths exist only under particular build flags, so low-coverage combinations can hide bugs.
- Study notes: this header explains why generated semantic code looks macro-driven and why the same architecture can support multiple execution engines.

## `sources/binutils-gdb/sim/common/cgen-fpu.c`
- Purpose: tiny helper layer for CGEN FP support.
- Important symbols/config: `cgen_sf_snan_p`, `cgen_df_snan_p`, and no-op error handler `cgen_fpu_ignore_errors`.
- Dependencies/integration: wraps `sim_fpu_is_nan`; provides a default callback for owners not interested in FP exceptions.
- Risks: `snan` helpers only test generic NaN status, not signaling-vs-quiet distinctions.
- Study notes: this file is intentionally minimal because most behavior lives in the ops vtable implementation.

## `sources/binutils-gdb/sim/common/cgen-fpu.h`
- Purpose: declares the abstract FP API used by CGEN simulators.
- Important symbols/config: typedefs `SF`, `DF`, `XF`, `TF`; `CGEN_FPCONV_KIND`; `CGEN_FPU`; enormous `struct cgen_fp_ops` vtable; initializer declaration `cgen_init_accurate_fpu`.
- Dependencies/integration: lets each simulator choose an FP backend by filling the ops table, while semantic code calls through a uniform interface.
- Risks: very wide API surface, and many targets/backends may only populate subsets; callers must respect missing-operation cases.
- Study notes: this is the contract implemented partly by `cgen-accfp.c`.

## `sources/binutils-gdb/sim/common/cgen-mem.h`
- Purpose: inline memory accessor generators for CGEN simulators.
- Important symbols/config: `GETMEM*`, `SETMEM*`, `GETIMEM*`, `GETT*`, `SETT*` macro families for integer and FP modes.
- Dependencies/integration: wraps `sim_core_read_unaligned_*` / `sim_core_write_unaligned_*`, and records profiling hooks `PROFILE_COUNT_READ/WRITE`.
- Risks: “unaligned” routines are always used, so alignment faults are not modeled here; target/host endian translation helpers must already be defined correctly.
- Study notes: generated semantic code usually reads/writes memory via these macros rather than raw sim-core calls.

## `sources/binutils-gdb/sim/common/cgen-ops.h`
- Purpose: semantic arithmetic/bit-manipulation helper macros and inline functions for generated interpreters.
- Important symbols/config: mode-specific ops like `ADDSI`, `SRLDI`, `ROLQI`; sign/zero extension macros; subword/join helpers; overflow/carry helpers `ADDCFSI`, `SUBOFDI`; fatal hook `cgen_rtx_error`.
- Dependencies/integration: used heavily by CGEN semantic code to keep generated instruction bodies portable and compact.
- Risks: many operations rely on C integer semantics and compile-time type sizes; DI paths split between macro and function implementations depending on `DI_FN_SUPPORT`.
- Study notes: when reading generated semantics, treat this file as the instruction-algebra standard library.

## `sources/binutils-gdb/sim/common/cgen-par.c`
- Purpose: implementation of the CGEN deferred write queue used for parallel/write-after execution models.
- Important symbols/config: many `sim_queue_*_write` helpers; executor `cgen_write_queue_element_execute`; overflow hook `cgen_write_queue_overflow`.
- Dependencies/integration: writes are stored in `CPU_WRITE_QUEUE(cpu)` and later committed via queue element execution; memory commits use `SETMEM*` helpers from `cgen-mem.h`.
- Risks: queue overflow aborts; write queue element types must stay synchronized with `cgen-par.h`; no recovery path on invalid kind.
- Study notes: even if a target does not use parallel execution today, these APIs define the generic buffering strategy.

## `sources/binutils-gdb/sim/common/cgen-par.h`
- Purpose: declarations and data structures for CGEN deferred write queues.
- Important symbols/config: `enum cgen_write_queue_kind`; `CGEN_WRITE_QUEUE_ELEMENT`; fixed-size `CGEN_WRITE_QUEUE` with size `64 * 4`; enqueue macros and function declarations.
- Dependencies/integration: included by CPU state and semantic code; consumed by `cgen-par.c`.
- Risks: fixed queue sizing is heuristic and overflow is fatal; union layout is broad and type discipline matters.
- Study notes: this header defines the serialization format for deferred register/memory/PC writes.

## `sources/binutils-gdb/sim/common/cgen-run.c`
- Purpose: generic `sim_resume` and engine dispatch loop for CGEN simulators.
- Important symbols/config: `sim_resume`, `engine_run_1`, `engine_run_n`, `prime_cpu`, step event handler `has_stepped`, fast/full engine selection via `cgen_get_fast_p`.
- Dependencies/integration: coordinates event scheduling, module resume/suspend, optional scache flush, `setjmp`/`longjmp` engine control, and per-CPU engine function pointers from `CGEN_CPU`.
- Risks: `fast_p` is cached statically after first computation; changing profiling/tracing later may not re-evaluate it. Behavior also depends on open mode and CPU count.
- Study notes: this is the canonical CGEN execution loop, contrasting with BPF’s custom interpreter loop.

## `sources/binutils-gdb/sim/common/cgen-scache.c`
- Purpose: simulator execution cache management for CGEN interpreters.
- Important symbols/config: install hook `sim_install_scache`; option table for `--scache-size` and `--profile-scache`; lifecycle `scache_init`, `scache_uninstall`, `scache_flush`; PBB helpers `scache_lookup`, `scache_lookup_or_alloc`.
- Dependencies/integration: allocates per-CPU cache structures based on target implementation properties; plugs into simulator modules/options and profiling.
- Risks: comments note heuristic/default sizing, imperfect hashing, and simplistic replacement; many branches are conditioned on `WITH_SCACHE_PBB` and related build flags.
- Study notes: useful for understanding performance-oriented CGEN execution, but the BPF hand-written simulator does not use it directly.

## `sources/binutils-gdb/sim/common/cgen-scache.h`
- Purpose: declarations and macros for per-CPU execution cache state.
- Important symbols/config: `SCACHE_MAP`, `CPU_SCACHE` fields/macros, `USING_SCACHE_P`, profiling counters/macros, flush/lookup prototypes.
- Dependencies/integration: embedded into `CGEN_CPU`; used by engine and profiling code.
- Risks: many members only exist under build flags, so consumers must respect configuration; address hashing assumes power-of-two sizing.
- Study notes: pairs with `cgen-scache.c`; most users touch it via macros rather than struct fields directly.

## `sources/binutils-gdb/sim/common/cgen-sim.h`
- Purpose: umbrella include for CGEN-based simulators.
- Important symbols/config: includes `cgen-defs`, scache/fpu/par/cpu/trace headers, then machine-generated `cpuall.h`.
- Dependencies/integration: expected include order after `sim-base.h`; centralizes common/generated CGEN simulator dependencies.
- Risks: generated `cpuall.h` is required for a usable build.
- Study notes: this is the main entry point a CGEN target would include instead of manually assembling headers.

## `sources/binutils-gdb/sim/common/cgen-trace.c`
- Purpose: tracing and disassembly support for CGEN simulators.
- Important symbols/config: trace state buffers `trace_buf`, `bufptr`; APIs `cgen_trace_insn_init`, `cgen_trace_insn`, `cgen_trace_result`, `cgen_trace_printf`; disassembly helpers `sim_cgen_disassemble_insn`, `sim_disasm_read_memory`.
- Dependencies/integration: uses `trace_printf`, profiling cycle counters, opcode/disassembler infrastructure, and target-provided `CPU_DISASSEMBLER`.
- Risks: fixed-size global trace buffer with `vsprintf`; current instruction state is global, so heterogeneous/multi-CPU tracing is explicitly noted as a future concern.
- Study notes: this file glues semantic tracing and opcode-level pretty-printing together.

## `sources/binutils-gdb/sim/common/cgen-trace.h`
- Purpose: declarations and convenience macros for CGEN tracing/disassembly.
- Important symbols/config: prototypes for trace functions; macros `CGEN_TRACE_INSN_*`, `CGEN_TRACE_RESULT`, `CGEN_TRACE_PRINTF`; pseudo-file type `SFILE`.
- Dependencies/integration: semantic code uses these macros so tracing can compile away cleanly when disabled.
- Risks: macro behavior depends on trace/profile flags and on `ARGBUF` fields being initialized correctly.
- Study notes: this is the public tracing surface; the `.c` file contains the formatting/runtime details.

## `sources/binutils-gdb/sim/common/cgen-types.h`
- Purpose: foundational CGEN scalar and address typedefs plus mode enumeration.
- Important symbols/config: `MODE_TYPE`, target scalar typedefs `QI/HI/SI/DI` etc., `ADDR`/`IADDR`, helper macros `GETLODI`, `MAKEDI`; config knobs `SIM_HAVE_ADDR_RANGE`, `DI_FN_SUPPORT`.
- Dependencies/integration: included early because `sim-base.h` and generated code depend on these types before `cgen-sim.h` is usable.
- Risks: `ADDR` and `IADDR` are aliases of `unsigned_address`, so width follows broader simulator configuration; some DI support varies by compiler.
- Study notes: this file defines the type vocabulary used almost everywhere in CGEN support.

## `sources/binutils-gdb/sim/common/cgen-utils.c`
- Purpose: assorted CGEN support code spanning mode-name tables, virtual instructions, fallback DI arithmetic, rotates, and fatal RTL error reporting.
- Important symbols/config: `cgen_mode_names`, `cgen_virtual_insn_table`, `cgen_insn_name`, `cgen_cpu_max_extra_bytes`, `ROR*`/`ROL*`, `cgen_rtx_error`.
- Dependencies/integration: supplies runtime helpers referenced by generated code and common engine code; includes inline instantiations from `cgen-mem.h` and `cgen-ops.h`.
- Risks: DI fallback implementations are only built under `DI_FN_SUPPORT`; rotate helpers assume nonzero shifts are in-range.
- Study notes: good place to find “missing” common functions that generated code references but does not define.

## `sources/binutils-gdb/sim/common/cgen.sh`
- Purpose: shell driver for generating CGEN simulator sources and headers.
- Important symbols/config: actions `arch`, `cpu`, `decode`, `cpu-decode`, `defs`, `desc`; sed-based substitution of `@arch@/@cpu@/@prefix@`; temp files `tmp-$$`; uses `${rootdir}/move-if-change`.
- Dependencies/integration: invokes Scheme generators `cgen-sim.scm` / `cgen-opc.scm`; outputs generated files like `arch.h`, `cpu*.c`, `decode*.c`, `model*.c`, `cpuall.h`.
- Risks: relies on positional-argument discipline and shell portability tricks (`shift` past `$9`); generator/output naming is convention-heavy.
- Study notes: this explains where CGEN-generated simulator files come from and why many names follow predictable suffix patterns.

## `sources/binutils-gdb/sim/common/create-version.sh`
- Purpose: generates a small `version.c` from `version.in` and BFD’s version date.
- Important symbols/config: extracts `BFD_VERSION_DATE` from `../bfd/version.h`, substitutes `DATE`, emits `const char version[]`.
- Dependencies/integration: build-time script, not runtime simulator logic.
- Risks: depends on specific format of `bfd/version.h` and `version.in`; no validation if extraction fails.
- Study notes: simple example of the build system generating tiny source artifacts from neighboring projects.

## `sources/binutils-gdb/sim/common/defs.h`
- Purpose: universal “include first” config bridge for simulator C files.
- Important symbols/config: conditionally includes gnulib `config.h` and simulator `config.h`; exports `ATTRIBUTE_FALLTHROUGH`; undefines package macros before re-including config.
- Dependencies/integration: every `.c` file includes this first to normalize configuration macros.
- Risks: include-order sensitive by design; wrong `SIM_TOPDIR_BUILD` handling would select the wrong config header.
- Study notes: many shared simulator sources assume this header has run before any system/header feature checks.

## `sources/binutils-gdb/sim/common/dv-cfi.c`
- Purpose: device-tree-configurable Common Flash Interface flash model implementing a small flash state machine and Intel command-set support.
- Important symbols/config: `enum cfi_state`; metadata structs `cfi_query`, `cfi_erase_region`, `cfi_cmdset`, `cfi`; command handlers `cmdset_intel_*`; I/O callbacks `cfi_io_read_buffer` / `cfi_io_write_buffer`; device init `cfi_finish`.
- Dependencies/integration: integrates with simulator hardware framework (`hw_*`, `sim_core_*` via device attachment), can back storage with mmap/file, and exposes a `dv_cfi_descriptor`.
- Risks: only Intel command set is implemented; several behaviors are marked XXX/TODO (vendor tables, lock behavior, validation); write-buffer support fields exist in metadata but the state machine is incomplete; file write support requires `mmap`.
- Study notes: this is a good example of non-CPU device modeling inside the simulator’s device tree.

## `sources/binutils-gdb/sim/common/dv-cfi.h`
- Purpose: constants for the CFI flash model and Intel command set.
- Important symbols/config: standard commands `CFI_CMD_*`, query offsets, Intel command IDs, status-register bits, manufacturer ID.
- Dependencies/integration: shared by `dv-cfi.c`; effectively the device model’s protocol/ABI constants.
- Risks: header only contains Intel-specific command-set support beyond generic CFI basics.
- Study notes: useful lookup table when reading the flash state machine.

## `sources/binutils-gdb/sim/common/dv-core.c`
- Purpose: root “core” device model bridging the hardware device tree to the simulator core memory map.
- Important symbols/config: attach/detach callbacks `dv_core_attach_address_callback`, DMA read/write callbacks, initializer `dv_core_finish`, descriptor table `dv_core_descriptor`.
- Dependencies/integration: uses `sim_core_attach/detach/read_buffer/write_buffer`; child devices view it as a normal parent device, while internally it fronts the global memory/core object.
- Risks: comments note address-space handling is simplistic and effectively assumes space 0; little policy beyond forwarding.
- Study notes: this file is the hardware-tree anchor that lets device models map regions into the simulator’s memory system.
