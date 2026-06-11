## `sources/binutils-gdb/gdb/i386-fbsd-nat.c`
- Purpose: native FreeBSD/i386 target implementation for live inferior register access, resume behavior, and kernel-VM PCB reconstruction.
- Important symbols: `i386_fbsd_nat_target` overrides `fetch_registers`, `store_registers`, `read_description`, `resume`; `have_ptrace_xmmregs` caches SSE capability; `i386fbsd_supply_pcb` reconstructs callee-saved state from `struct pcb`.
- Dependencies: FreeBSD `ptrace` requests (`PT_GETREGS`, `PT_GETFPREGS`, `PT_GETXMMREGS`, `PT_GETXSTATE`, `PT_GETFSBASE`, `PT_GETGSBASE`), regset helpers from `i386-fbsd-tdep.h`, XSAVE/FXSAVE/FSAVE helpers from `i387-tdep.h`, x86 FreeBSD nat base classes.
- Integration role: registered via `add_inf_child_target`; also hooks `bsd_kvm_add_target` for kernel virtual memory images. `read_description` selects the target description dynamically from XSAVE/XMM availability.
- Risks: capability probing is runtime and OS-version-sensitive; fetch/store paths rely on early returns to avoid expensive FP/XSAVE reads; `resume` contains a FreeBSD-specific EFLAGS trace-flag workaround that is subtle and easy to regress.
- Study notes: this file is the live-native counterpart to `i386-fbsd-tdep.c`; pay attention to the fallback order `XSAVE -> XMM -> FPREGS` and the fact that fs/gs base handling is conditional on kernel support macros.

## `sources/binutils-gdb/gdb/i386-fbsd-tdep.c`
- Purpose: FreeBSD/i386 ABI description for regset layouts, signal trampoline unwinding, TLS base lookup, and core-file register note handling.
- Important symbols: `i386_fbsd_gregmap`, `i386_fbsd_segbases_regmap`, `i386_fbsd_mcregmap`; exported `i386_fbsd_gregset`; tramp unwinders `i386_fbsd_sigframe` and `i386_fbsd64_sigframe`; `i386_fbsd_core_read_xsave_info`; `i386fbsd_iterate_over_regset_sections`; `i386fbsd_get_thread_local_address`; `i386fbsd_init_abi`.
- Dependencies: generic i386/i387 tdep, FreeBSD ABI helpers, SVR4 solib support, BFD section access for `.reg-xstate`, trampoline framework, `inferior` register fetches for `%gsbase`.
- Integration role: installs FreeBSD-specific gdbarch hooks for core description, XSAVE layout discovery, note emission, TLS resolution, and signal-frame unwinding.
- Risks: hard-coded offsets/sizes (`I386_SIGFRAME_UCONTEXT_OFFSET`, `I386_UCONTEXT_MCONTEXT_OFFSET`, `I386_SIZEOF_MCONTEXT_T`, XSAVE XCR0 offset) must track kernel/user ABI exactly; floating-point state in signal frames is explicitly not reconstructed here.
- Study notes: this file defines how FreeBSD core notes and signal contexts map into GDB’s register model; compare its regset note names (`.reg`, `.reg2`, `.reg-x86-segbases`, `.reg-xstate`) with the native file’s ptrace paths.

## `sources/binutils-gdb/gdb/i386-fbsd-tdep.h`
- Purpose: small shared interface for FreeBSD x86 XSAVE/core support.
- Important symbols: `i386_fbsd_core_read_xsave_info`, `i386_fbsd_core_read_x86_xsave_layout`, `I386_FBSD_XSAVE_XCR0_OFFSET`, and exported `i386_fbsd_gregset`.
- Dependencies: `x86-xstate.h` for `x86_xsave_layout`, `regset.h`, BFD types.
- Integration role: bridges native code and target-dependent ABI code around FreeBSD core-file XSAVE parsing.
- Risks: the single constant `I386_FBSD_XSAVE_XCR0_OFFSET` is ABI-critical; wrong values would silently mis-describe target register sets.
- Study notes: the comment states FreeBSD cores store an XSAVE note matching Linux layout, which explains why Linux-style XSAVE parsing helpers are reused.

## `sources/binutils-gdb/gdb/i386-gnu-tdep.c`
- Purpose: GNU Hurd i386 ABI support, mostly signal-trampoline recognition and gregset/sigcontext register mapping.
- Important symbols: `gnu_sigtramp_code`, `i386_gnu_sigtramp_start`, `i386_gnu_sigtramp_p`, `i386_gnu_sigcontext_addr`, `i386_gnu_sc_reg_offset`, `i386gnu_gregset_reg_offset`, `i386gnu_init_abi`.
- Dependencies: `extract-store-integer.h` for stack decoding, glibc and SVR4 shared-library helpers, generic i386 ELF ABI.
- Integration role: registers `GDB_OSABI_HURD`, enables TLS module address fetch via SVR4 link-map lookup, and teaches GDB how to unwind Hurd signal handlers.
- Risks: trampoline detection falls back to literal code matching in inferior memory, so any libc trampoline rewrite can break unwinding; offsets are sourced from Hurd headers and are fixed-width 32-bit assumptions.
- Study notes: unlike BSD/Linux files using `tramp_frame`, this one uses `tdep->sigtramp_p`/`sigcontext_addr` callbacks and static offset tables.

## `sources/binutils-gdb/gdb/i386-go32-tdep.c`
- Purpose: minimal DJGPP/GO32 i386 ABI description.
- Important symbols: `i386_go32_init_abi`, `i386_coff_osabi_sniffer`.
- Dependencies: generic i386 tdep, x86 target description helpers, OSABI sniffing for COFF `coff-go32-exe` / `coff-go32`.
- Integration role: registers a COFF sniffer and `GDB_OSABI_GO32`; configures DOS filesystem semantics, 16-bit unsigned `wchar_t`, no signal trampolines, and an x87-only default target description when no target description is present.
- Risks: explicitly disables SSE expectations; any DJGPP environment exposing richer register sets would need new target descriptions.
- Study notes: this is intentionally thin compared with Unix targets; the main ABI policy is “plain i386 + DOS quirks”.

## `sources/binutils-gdb/gdb/i386-linux-nat.c`
- Purpose: native GNU/Linux i386 live-debugging backend for ptrace register access, TLS register handling, libthread_db thread area queries, and Linux-specific resume behavior.
- Important symbols: `i386_linux_nat_target`; fallback single-register `fetch_register`/`store_register`; bulk `supply_gregset`/`fill_gregset` and `supply_fpregset`/`fill_fpregset`; `fetch_xstateregs`/`store_xstateregs`; `fetch_fpxregs`/`store_fpxregs`; `ps_get_thread_area`; `low_resume`.
- Dependencies: Linux ptrace APIs (`PTRACE_GETREGS`, `GETFPREGS`, `GETFPXREGS`, `GETREGSET`, `SYSCALL`, `SINGLESTEP`), `i386-linux-tdep.h` register numbers and offsets, `i387-tdep.h`, `x86-linux-nat.h`, TLS helpers from `nat/i386-linux.h`.
- Integration role: registered as `linux_target` and added as an inferior child target; live-native half of the Linux i386 support stack.
- Risks: many runtime capability fallbacks (`have_ptrace_getregs`, `have_ptrace_getfpxregs`, `have_ptrace_getregset`) produce complex control flow; the sigreturn single-step workaround edits saved signal context memory and depends on exact syscall/trampoline semantics.
- Study notes: fetch/store order is `GP regs -> XSAVE -> FPX -> legacy FP`, with TLS special-cased; this file is where kernel API reality is normalized into GDB’s regcache.

## `sources/binutils-gdb/gdb/i386-linux-tdep.c`
- Purpose: main Linux/i386 ABI implementation for register grouping, signal trampoline recognition, core-note layout, TLS note support, displaced stepping, syscall-number decoding, and process-record syscall modeling.
- Important symbols: `i386_linux_register_reggroup_p`; trampoline detectors `i386_linux_sigtramp_start`, `i386_linux_rt_sigtramp_start`, `i386_linux_sigtramp_p`, `i386_linux_dwarf_signal_frame_p`; `i386_linux_sigcontext_addr`; `i386_linux_write_pc`; giant syscall canonicalization machinery using `i386-syscalls.def`; `i386_linux_record_signal`; `i386_linux_get_syscall_number`; `i386_linux_gregset_reg_offset`; TLS regset helpers; `i386_linux_iterate_over_regset_sections`; `i386_linux_displaced_step_copy_insn`; `i386_linux_init_abi`.
- Dependencies: generic i386 ABI, Linux ABI helpers, glibc/SVR4 solib code, DWARF frame support, XML syscall descriptions, process-record engine, `x86-xstate` support, target descriptions from `arch/i386-linux-tdesc.h`.
- Integration role: registers `GDB_OSABI_LINUX`, expands the register file with `orig_eax` and optional TLS GDT pseudo-registers, defines how Linux core notes are read/written, and wires Linux-specific stepping/recording behavior into gdbarch.
- Risks: highly ABI-sensitive hard-coded offsets and sizes; syscall canonicalization table must stay aligned with generated syscall definitions and recording support; displaced-step hack intentionally mutates copied instruction bytes to avoid syscall-step confusion.
- Study notes: this is the densest file in the set. The key architectural split is between ABI description (`tdep`) and native ptrace mechanics (`nat`). The large `i386_linux_record_tdep` initializer encodes process-record’s structure-size model for 32-bit Linux syscalls.

## `sources/binutils-gdb/gdb/i386-linux-tdep.h`
- Purpose: Linux/i386 public tdep declarations and extra register-number definitions.
- Important symbols: `enum i386_linux_regnum` defining `I386_LINUX_ORIG_EAX_REGNUM` and `I386_LINUX_TLS_GDT_{0,1,2}`; `I386_LINUX_NUM_REGS`; `i386_linux_core_read_xsave_info`; `i386_linux_core_read_x86_xsave_layout`; `i386_linux_gregset_reg_offset`; inline `i386_is_tls_regnum_p`.
- Dependencies: `x86-xstate.h`, base `i386-tdep.h`.
- Integration role: shared contract between Linux native and Linux tdep code for extra pseudo-register numbering and XSAVE/core support.
- Risks: enum ordering is explicitly ABI-stable for remote/native interoperability; comments warn new entries must precede `I386_LINUX_NUM_REGS`.
- Study notes: `orig_eax` is not a cosmetic pseudo-register here; Linux code uses it to prevent incorrect syscall restart when GDB changes `%eip`.

## `sources/binutils-gdb/gdb/i386-netbsd-nat.c`
- Purpose: native NetBSD/i386 support for kernel virtual memory debugging plus generic BSD native inferior hookup.
- Important symbols: `i386nbsd_supply_pcb`; `the_i386_nbsd_nat_target` as `i386_bsd_nat_target<nbsd_nat_target>`.
- Dependencies: BSD nat templates, NetBSD `struct pcb` and `struct switchframe`, `bsd-kvm`.
- Integration role: registers the native child target and supplies a PCB decoder for `bsd_kvm_add_target`.
- Risks: PCB reconstruction assumes a specific `cpu_switch()`/`switchframe` layout and reads raw kernel memory at saved `%esp`; wrong kernel ABI would yield bogus unwind state.
- Study notes: compared with FreeBSD/OpenBSD nat files, this one is very small because most live-native behavior is inherited from the generic BSD nat template.

## `sources/binutils-gdb/gdb/i386-netbsd-tdep.c`
- Purpose: NetBSD/i386 ABI description including register layouts and several sigtramp variants across ABI versions.
- Important symbols: register offset tables `i386nbsd_r_reg_offset`, `i386nbsd_sc_reg_offset`, `i386nbsd_mc_reg_offset`; multiple `tramp_frame` signatures (`sc16`, `sc2`, `si2`, `si31`, `si4`); `i386nbsd_sigtramp_cache_init`; `i386nbsd_init_abi`; `i386nbsdelf_init_abi`.
- Dependencies: trampoline/trad-frame infrastructure, generic i386/i387 ABI, NetBSD ABI helpers, SVR4 solib support.
- Integration role: registers NetBSD ELF OSABI support, installs multiple signal trampoline unwinders, and configures NetBSD-specific gregset plus struct-return behavior.
- Risks: many literal trampoline byte sequences and fixed `ucontext`/`mcontext` offsets make this version-sensitive; floating-point state is not handled in the trampoline cache setup.
- Study notes: NetBSD chooses explicit `tramp_frame_prepend_unwinder` patterns instead of callback-style sigtramp sniffers, making supported kernel/libc variants visible in one place.

## `sources/binutils-gdb/gdb/i386-obsd-nat.c`
- Purpose: native OpenBSD/i386 support for PCB-based kernel debugging and sigtramp-location bootstrap.
- Important symbols: `i386obsd_supply_pcb`; `the_i386_obsd_nat_target`; init-time sysctl logic that sets `i386obsd_sigtramp_start_addr`/`end_addr`.
- Dependencies: BSD nat templates, OpenBSD `pcb`/`switchframe`, `sysctl` `VM_PSSTRINGS`, `bsd-kvm`, globals declared in `i386-obsd-tdep.c`.
- Integration role: adds the native inferior target, kernel-VM support, and optionally updates sigtramp address bounds from the running system.
- Risks: PCB decoding branches on `PCB_SAVECTX`; the sigtramp-address heuristic depends on `vm.psstrings` layout and assumes the trampoline sits directly below argv/env storage.
- Study notes: the native file and tdep file communicate through mutable global sigtramp bounds, which is a notable cross-file coupling.

## `sources/binutils-gdb/gdb/i386-obsd-tdep.c`
- Purpose: OpenBSD/i386 ABI support for signal trampolines, uthread register save areas, kernel trapframe unwinding, and basic regset layout.
- Important symbols: `i386obsd_sigtramp_p`; global `i386obsd_sigtramp_start_addr`/`end_addr`; `i386obsd_sc_reg_offset`; uthread helpers `i386obsd_supply_uthread` / `i386obsd_collect_uthread`; trapframe machinery `i386obsd_tf_reg_offset`, `i386obsd_trapframe_cache`, `i386obsd_trapframe_sniffer`; `i386obsd_init_abi`.
- Dependencies: OpenBSD/base BSD ABI helpers, frame unwind infrastructure, `bsd-uthread`, SVR4 solib support, generic i386/i387 code.
- Integration role: registers OpenBSD OSABI, installs signal-trampoline detection, user-thread register access callbacks, and a custom unwinder for kernel `calltrap`/`syscall1`/interrupt frames.
- Risks: sigtramp detection is heuristic and version-dependent, based on page alignment plus signature search; uthread offsets and trapframe offsets are hard-coded from libc/kernel layouts.
- Study notes: this file covers both userland and kernel debugging paths. The trapframe unwinder terminates when `%cs` shows a user-space transition, which is a key boundary rule.

## `sources/binutils-gdb/gdb/i386-sol2-nat.c`
- Purpose: Solaris x86 native `/proc` register packing/unpacking glue, with separate behavior for 64-bit-host and 32-bit-host builds.
- Important symbols: on LP64 hosts, `amd64_sol2_gregset64_reg_offset` and `amd64_sol2_gregset32_reg_offset` plus `amd64_*` supply/collect wrappers; on non-LP64 hosts, `regmap`, `supply_gregset`, `fill_gregset`, `supply_fpregset`, `fill_fpregset`; `INIT_GDB_FILE (amd64_sol2_nat)` publishes offset tables.
- Dependencies: Solaris `/proc` types from `<sys/procfs.h>`, gregset/fpregset layouts, amd64 helpers when building 64-bit GDB, generic i386/i387 helpers otherwise.
- Integration role: translates Solaris `/proc` register formats into GDB regcache format; the LP64 branch also sets global amd64 native offset tables for mixed-model debugging.
- Risks: behavior depends on the observer’s data model (`PR_MODEL_NATIVE`), and comments note 32-bit GDB cannot debug 64-bit Solaris targets through `/proc`; floating-point support on 32-bit uses only FSAVE-style state.
- Study notes: this is mostly marshalling code, not ABI policy. The split compile-time branches reflect Solaris `/proc` exposing observer-native layouts.

## `sources/binutils-gdb/gdb/i386-sol2-tdep.c`
- Purpose: Solaris i386 ABI description for gregset layout, signal context discovery via `ucontext_t`, and Solaris OSABI sniffing.
- Important symbols: `i386_sol2_gregset_reg_offset`; `i386_sol2_mcontext_addr`; `i386_sol2_init_abi`; `i386_sol2_osabi_sniffer`.
- Dependencies: generic i386 SVR4 ABI, Solaris common tdep helpers, SVR4 shared-library support, BFD section sniffing for `.SUNW_version`.
- Integration role: registers Solaris ELF OSABI, configures Solaris-specific gregset/fpregset sizes, and points signal unwinding at the `mcontext_t` embedded in `ucontext_t`.
- Risks: fixed `ucontext_addr + 36` offset is ABI-sensitive; `sizeof_fpregset = 380` embeds Solaris emulator/Weitek padding assumptions.
- Study notes: Solaris reuses SVR4 patterns heavily; the main local deltas are register layout and signal-frame address calculation.

## `sources/binutils-gdb/gdb/i386-syscalls.def`
- Purpose: generated source-of-truth list of Linux i386 syscall numbers used by macro expansion in `i386-linux-tdep.c`.
- Important symbols: `SYSCALL(number, name)` entries from `restart_syscall` through newer entries like `mseal`, `setxattrat`, `getxattrat`, `listxattrat`, `removexattrat`.
- Dependencies: consumed by preprocessor metaprogramming to build the `enum i386_syscall`; comments record generation from Linux `arch/x86/entry/syscalls/syscall_32.tbl` for Linux v6.13.
- Integration role: decouples the syscall-number inventory from the large canonicalization switch in `i386-linux-tdep.c`, making syscall-set refreshes mostly data updates.
- Risks: if regenerated without corresponding updates to canonicalization / process-record support, newer entries may still map to `gdb_sys_no_syscall`; comments indicate this file is generated, so manual edits are likely undesirable.
- Study notes: gaps in numbering are preserved, matching kernel numbering exactly; this file is data, but it materially affects `catch syscall` and process-record behavior through the consuming switch.
