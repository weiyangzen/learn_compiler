## `sources/binutils-gdb/gdb/alpha-linux-nat.c`
- Purpose: native Alpha GNU/Linux low-level target glue for ptrace-era register access, bridging GDB regcache with Linux native register slots and `linux_nat_trad_target`.
- Important symbols: `alpha_linux_nat_target::register_u_offset` maps GDB regnums to Alpha/Linux ptrace offsets; `supply_gregset` / `fill_gregset` and `supply_fpregset` / `fill_fpregset` adapt raw kernel greg/fpreg layouts to Alpha helpers; `ALPHA_UNIQUE_PTRACE_ADDR` hardcodes the ptrace slot for the PAL `UNIQUE` register.
- Dependencies: relies on `alpha_supply_int_regs`, `alpha_fill_int_regs`, `alpha_supply_fp_regs`, `alpha_fill_fp_regs` from Alpha common tdep; `gdbarch_pc_regnum`, `gdbarch_fp0_regnum`; Linux nat framework in `linux-nat-trad.h`; Alpha ptrace constants `PC`, `GPR_BASE`, `FPR_BASE`.
- Integration role: installs itself via `INIT_GDB_FILE`, assigns global `linux_target`, and registers an inferior child target for native Linux Alpha sessions.
- Risks: slot assumptions are ABI/kernel-layout sensitive; comments say PC is slot 32 and UNIQUE slot 33, but `register_u_offset` uses symbolic ptrace constants for PC and raw arithmetic elsewhere, so mismatches would break register fetch/store silently.
- Study notes: this file is intentionally thin; most semantics live in `alpha-tdep.c` helpers and Linux nat base classes.

## `sources/binutils-gdb/gdb/alpha-linux-tdep.c`
- Purpose: Alpha/Linux OSABI layer for signal trampolines, regset/core-note handling, and Alpha-specific Linux signal-number translation.
- Important symbols: `alpha_linux_sigtramp_offset[_1]` detects Linux sigreturn trampolines by exact instruction encodings; `alpha_linux_sigcontext_addr` computes `sigcontext`/`ucontext` location from trampoline flavor; `alpha_linux_{supply,collect}_{g,f}regset` define core/register-note transfer; `alpha_linux_gdb_signal_from_target` and `_to_target` map Alpha-specific signal numbering.
- Dependencies: `alpha_read_insn`, Alpha reg helpers, `linux_init_abi`, `alpha_dwarf2_init_abi`, SVR4 solib hooks, TLS hook `svr4_fetch_objfile_link_map`, generic Linux signal conversion fallbacks.
- Integration role: `alpha_linux_init_abi` fills `alpha_gdbarch_tdep` hooks (`dynamic_sigtramp_offset`, `sigcontext_addr`, `pc_in_sigtramp`, `jb_pc`, `jb_elt_size`) and registers regset iteration for core files.
- Risks: sigtramp recognition is hardcoded to a small set of instruction encodings and historical variants; future kernel trampoline changes or uncommon assembler encodings could defeat unwinding. Length checks allow missing PC/UNIQUE beyond minimum buffer size, so partial notes are tolerated but may reduce fidelity.
- Study notes: the file shows the Alpha port’s pattern of pushing OS-specific unwind knowledge into `alpha_gdbarch_tdep` rather than duplicating whole unwinders.

## `sources/binutils-gdb/gdb/alpha-netbsd-tdep.c`
- Purpose: NetBSD/Alpha ABI support for core-note register decoding, signal trampoline detection, and software single-step selection.
- Important symbols: `alphanbsd_supply_gregset` handles modern ELF core `.reg`; `alphanbsd_aout_supply_gregset` handles older combined a.out-style register layouts with a GDB-to-trapframe `regmap`; `alphanbsd_supply_fpregset` supplies FP regs and `FPCR`; `alphanbsd_sigtramp_offset` matches a fixed 4-instruction sigreturn sequence.
- Dependencies: Alpha common tdep, BSD Alpha helpers, NetBSD ABI init (`nbsd_init_abi`), SVR4 solib ops, `target_read_memory`, regcache raw supply.
- Integration role: `alphanbsd_init_abi` enables software single-step via `alpha_software_single_step`, registers sigtramp hooks in `alpha_gdbarch_tdep`, and exposes NetBSD core-note sections via `alphanbsd_iterate_over_regset_sections`.
- Risks: `alphanbsd_sigcontext_addr` is explicitly marked inaccurate for some NetBSD/alpha versions; mixed old/new core layout handling depends on size heuristics, so malformed notes could be misclassified.
- Study notes: unlike Linux, NetBSD detection reads literal bytes rather than decoded instructions, reflecting a fixed trampoline blob strategy.

## `sources/binutils-gdb/gdb/alpha-obsd-tdep.c`
- Purpose: OpenBSD/Alpha ABI support, mainly for randomized signal trampoline recognition and sigcontext recovery.
- Important symbols: `alphaobsd_sigtramp_offset` treats any page-aligned trampoline mapping as dynamic and returns intra-page offset; `alphaobsd_pc_in_sigtramp` validates the mapped page by checking two specific instructions (`lda $0,103($31)` and `call_pal callsys`); `alphaobsd_sigcontext_addr` derives `struct sigcontext *` differently depending on current PC phase within the trampoline.
- Dependencies: Alpha common tdep, OpenBSD shared-library resolver skip hook `obsd_skip_solib_resolver`, NetBSD regset iterator reused via `alphanbsd_iterate_over_regset_sections`.
- Integration role: installs OpenBSD ABI defaults, software single-step, SVR4 solib ops, and signal-frame hooks through `alpha_gdbarch_tdep`.
- Risks: detection assumes 8192-byte pages and fixed instruction offsets in the trampoline page; cross-version or ABI drift would affect unwinding. Reusing NetBSD regset section iterator implies core layout compatibility assumptions.
- Study notes: the sigcontext logic shows three distinct handoff phases: argument register, stack spill, then reload for `sigreturn`.

## `sources/binutils-gdb/gdb/alpha-tdep.c`
- Purpose: core Alpha architecture support for GDB: register metadata, float/int register-format conversion, call ABI, return-value ABI, prologue skipping, signal/unwind support, software single-step, and architecture initialization.
- Important symbols/configuration:
  - Register model: `alpha_register_names`, `alpha_cannot_fetch_register`, `alpha_cannot_store_register`, `alpha_register_reggroup_p`.
  - Format conversion: `alpha_lds`/`alpha_sts` implement Alpha FP register <-> 32-bit memory conversion; used by `alpha_convert_register_p`, `alpha_register_to_value`, `alpha_value_to_register`.
  - Call/return ABI: `alpha_push_dummy_call`, `alpha_extract_return_value`, `alpha_store_return_value`, `alpha_return_value`.
  - Unwinding: `alpha_sigtramp_frame_unwind`, `alpha_heuristic_frame_unwind`, `alpha_heuristic_proc_start`, `alpha_heuristic_analyze_probing_loop`.
  - Execution control: `alpha_skip_prologue`, `alpha_deal_with_atomic_sequence`, `alpha_next_pc`, `alpha_software_single_step`.
  - Regset helpers: `alpha_supply_int_regs`, `alpha_fill_int_regs`, `alpha_supply_fp_regs`, `alpha_fill_fp_regs`.
- Dependencies: pervasive GDB internals (`gdbarch`, frame/unwind framework, target memory, regcache, DWARF unwinder, target descriptions via `features/alpha.c`), plus OSABI overrides through `alpha_gdbarch_tdep`.
- Integration role: `alpha_gdbarch_init` sets default Alpha machine properties, installs register conversion and call ABI hooks, enables software stepping and breakpoints, then lets OSABI code refine behavior; finally appends signal and heuristic unwinders and default frame base logic.
- Risks:
  - Many heuristics depend on exact instruction encodings and limited scan windows; stripped binaries or compiler variations can degrade backtraces.
  - Return-value handling has explicit unsupported cases for 128-bit long double / complex long double writes.
  - Atomic-sequence stepping assumes short patterns and at most one branch; unusual LL/SC sequences fall back to generic stepping.
  - Signal unwinding depends on OSABI-provided offsets and callbacks being correct.
- Study notes: this file is the architectural center; the Alpha OS-specific files mostly plug into the extension points defined here (`alpha_gdbarch_tdep`, reg helpers, software step, sigtramp unwinder).

## `sources/binutils-gdb/gdb/alpha-tdep.h`
- Purpose: Alpha architecture public tdep header exposing register numbering, ABI constants, `alpha_gdbarch_tdep`, and helper prototypes.
- Important symbols/configuration: register constants (`ALPHA_*_REGNUM`), `ALPHA_NUM_REGS`, `ALPHA_REGISTER_SIZE`, `ALPHA_INSN_SIZE`, `ALPHA_NUM_ARG_REGS`; `alpha_gdbarch_tdep` fields for sigtramp hooks, sigcontext offsets, return-in-memory policy, and longjmp layout.
- Dependencies: includes `gdbarch.h`; forward-declares `regcache`; interfaces are implemented in `alpha-tdep.c` and consumed by OSABI/native files.
- Integration role: shared contract for Alpha Linux/BSD/native code; especially important are `dynamic_sigtramp_offset`, `sigcontext_addr`, and `pc_in_sigtramp`, which OSABI files populate.
- Risks: some fields are callback pointers with nullable defaults; callers must guard them, which the unwinder code does. Regnum values are ABI-stable and compatibility-sensitive.
- Study notes: the comments explain why some seemingly odd register slots remain reserved: remote protocol compatibility.

## `sources/binutils-gdb/gdb/amd-dbgapi-target.c`
- Purpose: full GDB target implementation for AMD GPU debugging through the AMD Debugger API, layered as an `arch_stratum` target alongside CPU/native targets.
- Important symbols/configuration:
  - Target and per-inferior state: `amd_dbgapi_target`, `amd_dbgapi_inferior_info`, `wave_info`, `wave_coordinates`.
  - Async/event pipeline: notifier FD handlers, `amd_dbgapi_async_event_handler`, `process_event_queue`, `process_one_event`, `wait`, `resume`, `stop`, `commit_resumed`.
  - Break/watch handling: `amd_dbgapi_target_breakpoint`, `insert_one_watchpoint`, `insert_initial_watchpoints`, `stopped_by_watchpoint`, `stopped_data_addresses`.
  - Register/memory access: `fetch_registers`, `store_registers`, `xfer_partial`, displaced stepping helpers.
  - Lifecycle/observers: attach/detach functions plus inferior/thread/signal/normal-stop observers.
  - User config: `set/show amdgpu precise-memory`, `set/show debug amd-dbgapi-lib log-level`, `set debug amd-dbgapi`.
- Dependencies: AMD Debugger API C library, AMDGPU arch tdep, GDB event loop/async system, breakpoint subsystem, thread/inferior registries, solib handling, observer framework, target stack, native target presence.
- Integration role: attaches the AMD library to native inferiors, watches runtime load/unload, pushes/unpushes itself dynamically when ROCm debugging becomes available, mirrors GPU waves as synthetic GDB threads (`ptid_is_gpu` convention from the header), and arbitrates between GPU and beneath CPU targets.
- Risks:
  - Correctness depends on careful state bookkeeping across async events, thread deletion, step/stop races, and runtime unload.
  - `ptid` encoding for GPU waves is an admitted convention hack (`lwp==1` with non-init pid); any collision with future ptid semantics would be serious.
  - Many invariants are asserted rather than recovered from; library/target skew or unexpected event ordering can terminate the session.
  - Watchpoint insertion currently rejects reduced-range watchpoints instead of decomposing them, limiting hardware flexibility.
- Study notes: this is a large cross-cutting integration file; the key design is “GPU debugging is opportunistic and per-inferior”, with runtime detection deciding whether the target is active.

## `sources/binutils-gdb/gdb/amd-dbgapi-target.h`
- Purpose: small shared interface for the AMD dbgapi target, defining handle utilities, observer-token accessors, GPU `ptid` conventions, and status helpers.
- Important symbols: `detail::is_amd_dbgapi_handle`, templated `operator==` / `operator!=` for handle structs, `ptid_is_gpu`, `get_amd_dbgapi_process_id`, `get_amd_dbgapi_wave_id`, `get_status_string`.
- Dependencies: AMD Debugger API header, GDB observable utilities, `inferior`, `ptid_t`.
- Integration role: consumed by the main implementation and likely other AMDGPU-facing code to identify GPU synthetic threads and convert AMD handle/status types into GDB-friendly forms.
- Risks: `ptid_is_gpu` is explicitly a temporary encoding trick and bakes in assumptions about impossible host `ptid` combinations; this is the main abstraction fragility in the interface.
- Study notes: the handle comparison templates normalize the AMD library’s opaque-handle structs into value semantics via `.handle`.

## `sources/binutils-gdb/gdb/amd64-bsd-nat.c`
- Purpose: common native register fetch/store helpers for AMD64 BSD targets, abstracting ptrace differences and FXSAVE handling.
- Important symbols: local `gdb_ptrace` wrapper handles NetBSD’s pid+lwp calling convention; `amd64bsd_fetch_inferior_registers` and `amd64bsd_store_inferior_registers` fetch/store `struct reg` and `struct fpreg`, delegating packing to `amd64_supply_native_gregset`, `amd64_collect_native_gregset`, `amd64_supply_fxsave`, `amd64_collect_fxsave`.
- Dependencies: BSD ptrace headers, `amd64-tdep.h`, `amd64-nat.h`, `x86-bsd-nat.h`, `inf-ptrace.h`.
- Integration role: implementation backing the templated target wrapper in `amd64-bsd-nat.h`; reused by concrete BSD nat targets.
- Risks: assumes OS `struct reg`/`struct fpreg` match the supply/collect helpers; NetBSD special-case is compile-time only, so portability is deliberately platform-conditional.
- Study notes: this file is intentionally generic and does not decide target registration itself.

## `sources/binutils-gdb/gdb/amd64-bsd-nat.h`
- Purpose: template wrapper that turns the common BSD AMD64 register helpers into a target class mixin.
- Important symbols: `amd64bsd_fetch_inferior_registers`, `amd64bsd_store_inferior_registers` declarations; `template<class BaseTarget> class amd64_bsd_nat_target`.
- Dependencies: `x86-bsd-nat.h`; implementation functions from `amd64-bsd-nat.c`.
- Integration role: lets concrete BSD nat targets inherit x86 BSD behavior plus AMD64 register overrides without code duplication.
- Risks: very thin; correctness entirely depends on the C file helpers and the base target’s other behaviors.
- Study notes: this is a common GDB pattern for per-OS native target composition.

## `sources/binutils-gdb/gdb/amd64-darwin-tdep.c`
- Purpose: Darwin x86-64 OSABI layer, especially signal-frame unwinding and Darwin-specific thread-state register mapping.
- Important symbols: `amd64_darwin_thread_state_reg_offset` maps Mach `x86_thread_state64` slots to GDB regnums; `amd64_darwin_sigcontext_addr` finds `mcontext` through the saved fourth signal-handler argument in `%rbx`; `x86_darwin_init_abi_64` configures ABI, sigtramp hooks, `jb_pc_offset`, and Darwin solib ops.
- Dependencies: AMD64 generic ABI init, Darwin/i386 tdep, Mach/Darwin solib support, DWARF frame hooks.
- Integration role: registers `GDB_OSABI_DARWIN` for `bfd_arch_i386`/`bfd_mach_x86_64`; populates i386/amd64 shared tdep structure fields used by common unwinding code.
- Risks: sigcontext discovery depends on exact Darwin user-context layout offsets (`48`, then `+16` to first register slot); structure drift would break unwinding.
- Study notes: although this is AMD64-specific, it reuses i386 Darwin infrastructure heavily through `i386_gdbarch_tdep`.

## `sources/binutils-gdb/gdb/amd64-darwin-tdep.h`
- Purpose: header exposing Darwin x86-64 thread-state register-offset metadata.
- Important symbols: `amd64_darwin_thread_state_reg_offset[]`, `amd64_darwin_thread_state_num_regs`.
- Dependencies: consumed by Darwin-related code that needs register layout knowledge.
- Integration role: shared declaration point for Darwin AMD64 thread-state mapping.
- Risks: none beyond keeping offsets synchronized with Mach thread structures.
- Study notes: the header is data-only; semantics live in the `.c` file.

## `sources/binutils-gdb/gdb/amd64-dicos-tdep.c`
- Purpose: OSABI support for DICOS on x86-64, with an ELF sniffer to recognize DICOS load modules.
- Important symbols: `amd64_dicos_init_abi` initializes generic AMD64 ABI then applies `dicos_init_abi`; `amd64_dicos_osabi_sniffer` checks target name `elf64-x86-64` and `dicos_load_module_p(abfd, 72)`.
- Dependencies: `amd64_init_abi`, SSE-only target description, DICOS helper APIs from `dicos-tdep.h`.
- Integration role: registers both an OSABI sniffer and the DICOS ABI initializer for AMD64 binaries.
- Risks: the sniffer hardcodes a 72-byte load-module header expectation; format variation would cause missed detection.
- Study notes: very small file; actual DICOS semantics live in shared DICOS support.

## `sources/binutils-gdb/gdb/amd64-fbsd-nat.c`
- Purpose: FreeBSD/amd64 native target implementation covering live register access, FS/GS base handling, XSAVE support, 32-bit inferior compatibility, and kernel-VM PCB reconstruction.
- Important symbols/configuration:
  - Target class: `amd64_fbsd_nat_target` with `fetch_registers`, `store_registers`, `read_description`.
  - Regset adaptation: `amd64_fbsd32_gregmap` / `amd64_fbsd32_gregset`, `find_gregset`.
  - Live register access: ptrace `PT_GETREGS`, `PT_GET/SETFSBASE`, `PT_GET/SETGSBASE`, `PT_GET/SETXSTATE`, `PT_GET/SETFPREGS`.
  - KVM support: `amd64fbsd_supply_pcb` reconstructs preserved registers from `struct pcb`.
- Dependencies: FreeBSD ptrace/user/pcb APIs, generic AMD64 and i386 target-description helpers, x86 FreeBSD nat base classes, `bsd_kvm`.
- Integration role: native inferior child target for FreeBSD AMD64; dynamically chooses 32-bit vs 64-bit descriptions and exposes kernel crash dump PCB register recovery through `bsd_kvm_add_target`.
- Risks:
  - Heavy kernel-version and ptrace-feature conditionality; FS/GS base and XSAVE paths depend on build-time and runtime support.
  - PCB reconstruction is version-sensitive and partially gated by FreeBSD version macros.
  - 32-bit inferior support depends on the synthetic gregset map matching amd64 `struct reg` layout.
- Study notes: `read_description` is the key bridge deciding whether the inferior is really i386 or amd64 despite being debugged by the same native port.

## `sources/binutils-gdb/gdb/amd64-fbsd-tdep.c`
- Purpose: FreeBSD/amd64 ABI layer covering regset/core-note layouts, sigtramp unwinding, TLS address resolution, and core target description selection.
- Important symbols:
  - Register maps/regsets: `amd64_fbsd_gregmap`, `amd64_fbsd_segbases_regmap`, `amd64_fbsd_mcregmap`, exported `amd64_fbsd_gregset`.
  - Signal trampoline: `amd64_fbsd_sigframe_init` and `amd64_fbsd_sigframe` describe the `sys_sigreturn` stub and map `ucontext/mcontext`.
  - Core/xsave support: `amd64fbsd_core_read_description`, `amd64fbsd_{supply,collect}_xstateregset`, `amd64fbsd_iterate_over_regset_sections`.
  - TLS: `amd64fbsd_get_thread_local_address` reads `%fsbase` and delegates to `fbsd_get_thread_local_address`.
- Dependencies: FreeBSD/i386 tdep, tramp-frame and trad-frame frameworks, x86 XSAVE helpers, SVR4 solib/TLS link-map helpers.
- Integration role: registers FreeBSD AMD64 OSABI, extends generic amd64 ABI with FreeBSD-specific note sections and sigframe unwinder, and exposes TLS lookup.
- Risks: mcontext and sigframe offsets are layout-dependent; floating-point state in signal frames is explicitly not unwound yet, reducing fidelity for FP-heavy stops.
- Study notes: this file pairs with `amd64-fbsd-nat.c`: nat code handles live ptrace state, tdep handles ABI/core/signal semantics.

## `sources/binutils-gdb/gdb/amd64-fbsd-tdep.h`
- Purpose: minimal header exporting the FreeBSD AMD64 general-register regset object.
- Important symbols: `extern const struct regset amd64_fbsd_gregset;`
- Dependencies: `regset.h`; used by nat code and possibly core-note readers.
- Integration role: cross-file declaration tie between FreeBSD tdep and nat layers.
- Risks: none beyond object-layout consistency.
- Study notes: intentionally tiny interface.

## `sources/binutils-gdb/gdb/amd64-gnu-tdep.c`
- Purpose: GNU Hurd x86-64 ABI support, mainly signal trampoline recognition and sigcontext/gregset layout mapping.
- Important symbols: `gnu_sigtramp_code` literal instruction sequence; `amd64_gnu_sigtramp_start` and `amd64_gnu_sigtramp_p` detect the trampoline either by symbol name `"trampoline"` or memory signature; `amd64_gnu_sigcontext_addr` derives `sigcontext` from stack layout; `amd64_gnu_sc_reg_offset` and `amd64_gnu_gregset_reg_offset` define register layout mappings.
- Dependencies: generic amd64 ABI init, glibc and SVR4 solib helpers, memory extraction utilities.
- Integration role: registers `GDB_OSABI_HURD` for amd64, sets sigtramp callbacks and gregset metadata in `i386_gdbarch_tdep`, and enables TLS/module-address support.
- Risks: trampoline matching relies on a fixed code blob and a fixed tail offset from return address; any libc trampoline rewrite could break signal-frame identification.
- Study notes: this is recent code (`Copyright ... 2024-2026`) and comparatively self-contained.

## `sources/binutils-gdb/gdb/amd64-linux-nat.c`
- Purpose: GNU/Linux x86-64 native target code for live register access, XSAVE/FXSAVE handling, 32-bit inferior compatibility, TLS register access, thread-local storage lookup for `libthread_db`, and siginfo layout fixups.
- Important symbols/configuration:
  - Target class: `amd64_linux_nat_target` overriding `fetch_registers`, `store_registers`, `low_siginfo_fixup`.
  - 32-bit-on-64-bit support: `amd64_linux_gregset32_reg_offset`; `amd64_linux_collect_native_gregset` sign-extends `EAX` into `RAX` to preserve Linux syscall restart semantics.
  - Core/native reg transfer: `supply_gregset`, `fill_gregset`, `supply_fpregset`, `fill_fpregset`.
  - TLS / thread area: `ps_get_thread_area` handles i386 TLS GDT vs amd64 FS/GS base lookup.
  - Init: populates global `amd64_native_gregset{32,64}_*` tables and registers the Linux nat target.
- Dependencies: Linux ptrace, regset/uio headers, AMD64/i386/x86 Linux tdep and nat helpers, XSAVE support, proc-service API, siginfo conversion helpers.
- Integration role: native Linux inferior child target for amd64; also provides process-service callback used by `libthread_db` and supports mixed 32/64-bit inferiors under one GDB.
- Risks:
  - Mixed-width handling is subtle; the `EAX` sign-extension workaround is there specifically to avoid restarted-syscall breakage when restoring 32-bit inferiors.
  - XSAVE path depends on `have_ptrace_getregset`; kernels with partial or buggy XSAVE copying require defensive zero-initialization.
  - `low_siginfo_fixup` uses current-frame architecture to decide 32-bit/x32/native translation, so wrong frame context would misconvert siginfo.
- Study notes: this file is a good example of GDB’s “amd64 native debugger but possibly i386 inferior” complexity; many branches exist solely for cross-width correctness.
