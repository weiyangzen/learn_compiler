## `sources/binutils-gdb/gdb/amd64-linux-tdep.c`
Purpose: Linux/x86-64 and x32 OSABI glue for GDB. It binds generic AMD64 machinery to Linux-specific register layouts, signal trampolines, syscall handling, core-note formats, TLS lookup, CET shadow stack, LAM tag stripping, DTrace probe patching, and process record/replay.

Important symbols/configuration:
- `amd64_linux_gregset_reg_offset` and `amd64_linux_sc_reg_offset` hardcode Linux `struct user` and `struct sigcontext` register offsets, including `fs_base`, `gs_base`, and pseudo-register `orig_rax`.
- `amd64_linux_sigtramp_*` functions detect `__restore_rt` by byte pattern, with separate x32 trampoline bytes.
- `amd64_canonicalize_syscall` is the large amd64/x32-to-`gdb_syscall` translation table used by process record.
- `amd64_linux_record_tdep` / `amd64_x32_linux_record_tdep` embed ABI sizes, argument-register mappings, and ioctl constants for syscall replay.
- `amd64_linux_lam_untag_mask` parses `/proc/<pid>/status` `untag_mask:` to clear non-address bits for watchpoints.
- `amd64_linux_shadow_stack_*` and `amd64_linux_dwarf2_prev_ssp` add CET user shadow-stack support to writes, unwinding, and core notes.

Dependencies/integration:
- Extends `i386_gdbarch_tdep` via `amd64_linux_init_abi_common`, then registers Linux and x32 OSABIs in `INIT_GDB_FILE`.
- Uses external helpers from Linux record/replay, TLS/SVR4 solib handling, xsave/xstate parsing, DTrace expression building, DWARF unwinding, and CET/x86 helpers.
- Core files integrate via `.reg`, `.reg2`, `.reg-xstate`, and optional `.reg-ssp` sections.

Risks:
- Many offsets and struct sizes are kernel-ABI constants; drift or partial support breaks unwinding/replay subtly.
- Syscall support is allowlist-based; unknown syscalls hard-fail process record.
- LAM parsing assumes `/proc/<pid>/status` contains a parseable `untag_mask:` line.
- Shadow-stack logic depends on `/proc/PID/smaps`-style range detection and target register availability.

Study notes:
- This file is the main Linux-specific extension layer on top of `amd64-tdep.c`.
- The x32 path is not just “32-bit pointers”: it reuses AMD64 registers/instructions with different syscall numbers and ABI sizes.
- `write_pc` clearing `orig_rax` is a key Linux-specific correctness fix for interrupted syscalls.

## `sources/binutils-gdb/gdb/amd64-linux-tdep.h`
Purpose: Linux AMD64/x32 declarations shared by Linux target code, mainly pseudo-register numbering and syscall enums for record/replay.

Important symbols/configuration:
- `AMD64_LINUX_ORIG_RAX_REGNUM` defines the Linux-only pseudo-register used for syscall restart state.
- `AMD64_LINUX_NUM_REGS` expands the register file to include `orig_rax`.
- `enum amd64_syscall` lists native amd64 syscall numbers.
- `enum amd64_x32_syscall` lists x32 syscall numbers, including the `0x40000000` discriminator bit and high-number x32-specific entries.

Dependencies/integration:
- Consumed by `amd64-linux-tdep.c` for syscall decoding, XML syscall support, and process record canonicalization.

Risks:
- The enums are partial ABI mirrors; omissions or stale values surface as replay gaps rather than compile-time failures.
- x32 numbering mixes base-bit-tagged values and high extended numbers, so misclassification is easy.

Study notes:
- This header is mostly ABI data, not logic.
- The `orig_rax` numbering contract must stay aligned with the Linux gregset mapping.

## `sources/binutils-gdb/gdb/amd64-nat.c`
Purpose: Shared native-register marshaling for AMD64 hosts, especially for debugging both 64-bit and compat 32-bit inferiors using host gregsets.

Important symbols/configuration:
- Global pointers `amd64_native_gregset32_reg_offset` / `amd64_native_gregset64_reg_offset` are platform-supplied mappings.
- `amd64_native_gregset_reg_offset` selects 32-bit vs 64-bit mapping from `gdbarch_bfd_arch_info(...)->bits_per_word`.
- `amd64_supply_native_gregset` and `amd64_collect_native_gregset` move data between native gregset buffers and GDB `regcache`.
- 32-bit collection zero-extends legacy 32-bit GPRs and segment registers into 64-bit host slots before collecting.

Dependencies/integration:
- Used by OS-specific native backends after they install the right offset tables.
- Depends on `i386-tdep.h`, `amd64-tdep.h`, and `regcache`.

Risks:
- Correctness depends on external initialization of the global offset tables before use.
- The 32-bit path relies on little-endian layout assumptions and host struct compatibility.

Study notes:
- This file is intentionally generic; it does not know Linux/BSD layouts itself.
- The zero-extension logic is the key compat-mode detail.

## `sources/binutils-gdb/gdb/amd64-nat.h`
Purpose: Declaration surface for the shared native AMD64 gregset helpers.

Important symbols/configuration:
- Exposes mutable globals for 32-bit and 64-bit gregset layouts.
- Declares `amd64_native_gregset_supplies_p`, `amd64_supply_native_gregset`, and `amd64_collect_native_gregset`.

Dependencies/integration:
- Included by OS-native backends such as NetBSD/OpenBSD to install host-specific mappings.

Risks:
- API design is stateful through globals, so ordering matters and concurrent multi-layout use would be fragile.

Study notes:
- Minimal header; the main thing to remember is that OS backends must populate the mapping globals.

## `sources/binutils-gdb/gdb/amd64-netbsd-nat.c`
Purpose: NetBSD/amd64 native backend bootstrap, specializing the shared native gregset helpers for NetBSD layouts and compat i386-on-amd64 debugging.

Important symbols/configuration:
- `amd64nbsd32_r_reg_offset` maps NetBSD amd64 `struct reg` slots onto GDB’s i386 register order for 32-bit inferiors.
- `the_amd64_nbsd_nat_target` instantiates `amd64_bsd_nat_target<nbsd_nat_target>`.

Dependencies/integration:
- In `INIT_GDB_FILE`, it sets the shared globals from `amd64-nat.h`, reuses `amd64nbsd_r_reg_offset` from `amd64-netbsd-tdep.c`, and registers the inferior child target.

Risks:
- Cross-file coupling is strong: the native file assumes `amd64nbsd_r_reg_offset` shape and `AMD64_NUM_GREGS` consistency from the tdep side.

Study notes:
- This is almost pure wiring code; the interesting part is the compat-32 offset table.

## `sources/binutils-gdb/gdb/amd64-netbsd-tdep.c`
Purpose: NetBSD/amd64 OSABI layer for unwinding, signal trampolines, gregset layout, and shared-library conventions.

Important symbols/configuration:
- `amd64nbsd_sigtramp_p` defers signal-trampoline detection to `nbsd_pc_in_sigtramp`.
- `amd64nbsd_mcontext_addr` uses `%r15` as the entry-time `ucontext` pointer and a fixed `+56` offset to `mcontext`.
- `amd64nbsd_r_reg_offset` is the NetBSD amd64 gregset mapping.
- `amd64nbsd_init_abi` sets `jb_pc_offset`, sigtramp hooks, sigcontext register layout, and SVR4 solib ops.

Dependencies/integration:
- Builds on `amd64_init_abi`, then `nbsd_init_abi`.
- Registered for `GDB_OSABI_NETBSD` in `INIT_GDB_FILE`.

Risks:
- Signal-context recovery is entirely ABI-offset-based.
- Native code assumes `ARRAY_SIZE(amd64nbsd_r_reg_offset) == AMD64_NUM_GREGS`.

Study notes:
- Compared with Linux/OpenBSD, NetBSD signal unwinding is simpler here because a helper identifies sigtramps and `%r15` carries `ucontext`.

## `sources/binutils-gdb/gdb/amd64-obsd-nat.c`
Purpose: OpenBSD/amd64 native backend bootstrap plus kernel-VM PCB recovery support.

Important symbols/configuration:
- `amd64obsd32_r_reg_offset` maps OpenBSD amd64 host register layout to GDB i386 register numbering for compat inferiors.
- `amd64obsd_supply_pcb` reconstructs a thread’s saved registers from `struct pcb` and `struct switchframe`, distinguishing `cpu_switch()` frames from `savectx()` core-dump state.
- `the_amd64_obsd_nat_target` is the OpenBSD inferior target instance.

Dependencies/integration:
- Initializes shared native gregset globals, installs the target, and registers PCB-based kernel debugging via `bsd_kvm_add_target`.

Risks:
- PCB reconstruction depends on exact kernel stack-frame layout and only partially recovers registers in the `savectx()` case.
- Assumes readable kernel memory and valid `pcb_rsp`/`pcb_rbp`.

Study notes:
- The PCB path is the notable nonstandard part; it is for kernel virtual memory images, not ordinary user processes.

## `sources/binutils-gdb/gdb/amd64-obsd-tdep.c`
Purpose: OpenBSD/amd64 OSABI support covering signal trampolines, sigcontext layouts, user-thread register save areas, and kernel trap-frame unwinding.

Important symbols/configuration:
- `amd64obsd_sigtramp_p` detects sigtramps heuristically by checking for unmapped/page-local code bytes matching `sigreturn` sequences using either `syscall` or legacy `int $0x80`.
- `amd64obsd_sigcontext_addr` decides whether `%rsp` or saved `%rdi` points to `struct sigcontext` depending on where execution is in the trampoline.
- `amd64obsd_r_reg_offset`, `amd64obsd_sc_reg_offset`, and `amd64obsd_uthread_reg_offset` encode register save layouts for gregset, sigcontext, and libpthread uthread frames.
- `amd64obsd_supply_uthread` / `amd64obsd_collect_uthread` translate between OpenBSD user-thread stacks and `regcache`.
- `amd64obsd_trapframe_*` add a custom kernel trap-frame unwinder keyed by symbols like `calltrap`, `osyscall1`, `Xsyscall`, and `Xintr`.

Dependencies/integration:
- Builds on `amd64_init_abi` and `obsd_init_abi`, installs BSD uthread hooks, SVR4 solib ops, and prepends a kernel-frame unwinder.

Risks:
- Several mechanisms are heuristic or symbol-name based.
- Fixed offsets into thread structures and signal/trap frames are brittle across OS revisions.
- Uthread collection rewrites live stack memory; bad offsets would corrupt state.

Study notes:
- This file is broader than most OSABI layers because OpenBSD exposes both user-thread save formats and kernel trap frames to GDB.

## `sources/binutils-gdb/gdb/amd64-ravenscar-thread.c`
Purpose: AMD64 support for Ravenscar task/thread context decoding.

Important symbols/configuration:
- `register_layout[]` maps the Ravenscar `Context_Buffer` record to GDB register numbers; only callee-saved GPRs plus `RIP`, `RFLAGS`, and `RSP` are stored.
- `amd64_ravenscar_ops` instantiates `ravenscar_arch_ops` from that layout.
- `register_amd64_ravenscar_ops` installs the ops on a `gdbarch`.

Dependencies/integration:
- Uses generic Ravenscar machinery from `ravenscar-thread.h` and is called from `amd64_init_abi`.

Risks:
- The layout must exactly match the Ada runtime’s `Context_Buffer`; unsaved caller registers are intentionally unavailable.

Study notes:
- Very small but important: it defines the ABI contract between GDB and Ravenscar runtime context-switch records.

## `sources/binutils-gdb/gdb/amd64-ravenscar-thread.h`
Purpose: Declaration for AMD64 Ravenscar registration.

Important symbols/configuration:
- Exposes `register_amd64_ravenscar_ops(struct gdbarch *)`.

Dependencies/integration:
- Included by `amd64-tdep.c` to attach Ravenscar support during ABI init.

Risks:
- None beyond keeping the declaration aligned with the implementation.

Study notes:
- Pure interface header.

## `sources/binutils-gdb/gdb/amd64-sol2-tdep.c`
Purpose: Solaris/AMD64 OSABI support for gregset layout, signal-context discovery, and shared-library conventions.

Important symbols/configuration:
- `amd64_sol2_gregset_reg_offset` maps Solaris `gregset_t` to GDB register order.
- `amd64_sol2_mcontext_addr` recovers `ucontext_t` from `(%rsp + 8)` and then applies a fixed `+72` offset to `mcontext_t`.
- `amd64_sol2_init_abi` installs gregset sizes, sigtramp hooks via `sol2_sigtramp_p`, sigcontext mapping, and SVR4 solib ops.

Dependencies/integration:
- Builds on `amd64_init_abi` and `sol2_init_abi`.
- Registered for Solaris OSABI in `INIT_GDB_FILE`.

Risks:
- Like other OSABI files, this relies on fixed libc/kernel frame layout assumptions.

Study notes:
- Solaris support here is compact; most behavior comes from shared AMD64 and generic Solaris helpers.

## `sources/binutils-gdb/gdb/amd64-tdep.c`
Purpose: Core architecture support for AMD64 in GDB. It defines register naming/numbering, DWARF mappings, pseudo-register behavior, SysV ABI argument/return classification, dummy calls, prologue/epilogue analysis, stack unwinding, displaced stepping/instruction relocation, floating-point/xsave marshaling, longjmp target lookup, SystemTap syntax hooks, and optional x32 ABI adjustments.

Important symbols/configuration:
- Register metadata: `amd64_register_names`, AVX/AVX512/ZMM/K/PKRU name tables, `amd64_dwarf_regmap`, and `amd64_arch_regmap`.
- Pseudo-register handlers: `amd64_pseudo_register_name`, `amd64_pseudo_register_read_value`, `amd64_pseudo_register_write`, and `amd64_ax_pseudo_register_collect`.
- ABI classification: `enum amd64_reg_class`, `amd64_classify*`, `amd64_return_value`, `amd64_push_arguments`, and `amd64_push_dummy_call` implement SysV AMD64 calling rules, including aggregate classification and x87/SSE cases.
- Displaced stepping: `amd64_insn`, opcode tables, prefix parsing, RIP-relative rewrite via `fixup_riprel`, instruction relocation, call/jump/syscall classification, and `amd64_displaced_step_fixup`.
- Unwinding/prologue logic: `amd64_analyze_*`, `amd64_frame_cache`, signal-trampoline unwinder, epilogue unwinders, and `amd64_skip_prologue`.
- FP/XSTATE handling: `amd64_fpregset`, `amd64_supply_fxsave/xsave`, `amd64_collect_fxsave/xsave`.
- ABI initialization: `amd64_init_abi`, `amd64_x32_init_abi`, and `amd64_target_description`.
- Self-tests validate instruction decoding and RIP-relative/VEX/EVEX fixups.

Dependencies/integration:
- This is the architecture base that OSABI files extend.
- Relies heavily on `i386_gdbarch_tdep`, i387 helpers, x86 xstate/target-description code, frame infrastructure, symbol/line tables, and SystemTap support.
- Registers both generic AMD64 and generic x32 “no OSABI” handlers in `INIT_GDB_FILE`.

Risks:
- Prologue analysis is heuristic and compiler-pattern driven; unusual codegen can degrade unwinding.
- Displaced stepping logic must correctly parse many prefix families; bugs here can corrupt execution when single-stepping relocated instructions.
- Aggregate ABI classification is subtle, especially for packed/unaligned/C++ types.
- Several behaviors intentionally trust producer metadata or line tables, which can vary by compiler quality.

Study notes:
- This is the architectural center of the subset; read it before the OS-specific tdep files.
- The main conceptual clusters are: register model, SysV calling convention, unwind/prologue analysis, and displaced instruction execution.
- `amd64_x32_init_abi` shows that x32 is layered on the same machine model with narrower `long`/pointer types and different pseudo-register typing.
