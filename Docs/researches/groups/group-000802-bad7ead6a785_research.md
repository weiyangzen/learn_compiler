## `sources/bpf-next/arch/parisc/include/asm/spinlock_types.h`
Purpose: defines PA-RISC raw spinlock and rwlock storage/layout.

Important symbols/configuration:
- `__ARCH_SPIN_LOCK_UNLOCKED_VAL` is the unlocked word pattern (`0x1a46`).
- `SPINLOCK_BREAK_INSN` encodes `break 6,6`, likely used by low-level lock code.
- `arch_spinlock_t` stores `lock[4]`; unlocked state repeats the same magic value in all slots.
- `arch_rwlock_t` combines `lock_mutex` plus `counter`; comments document the reader/writer encoding.

Dependencies/integration:
- Pure type/header contract for arch lock code and generic locking infrastructure.

Risks/study notes:
- Lock state is ABI-like for assembly/C coordination; changing layout or magic values would break low-level lock code.
- RW lock semantics are encoded numerically, so any implementation must preserve the documented transitions.

## `sources/bpf-next/arch/parisc/include/asm/string.h`
Purpose: advertises PA-RISC arch-specific `memset` and `memcpy`.

Important symbols/configuration:
- `__HAVE_ARCH_MEMSET`, `__HAVE_ARCH_MEMCPY`.
- Prototypes for `memset` and `memcpy`.

Dependencies/integration:
- Overrides generic string routines when this arch provides optimized implementations.

Risks/study notes:
- Prototype mismatch here would be user-visible to kernel C code.
- No inline behavior here; implementation lives elsewhere.

## `sources/bpf-next/arch/parisc/include/asm/superio.h`
Purpose: constants and struct definitions for National Semiconductor SuperIO support on PA-RISC.

Important symbols/configuration:
- PCI config offsets like `SIO_ACPIBAR`, `SIO_SP1BAR`, `CFG_IR_*`.
- IRQ line assignments (`USB_IRQ`, `SP1_IRQ`, etc.).
- `struct superio_device` records BARs, IRQ enable state, and backing PCI functions.
- `is_superio_device(x)` matches NS vendor/device IDs.
- Function-number constants `SUPERIO_IDE_FN`, `SUPERIO_LIO_FN`, `SUPERIO_USB_FN`.

Dependencies/integration:
- Depends on PCI types/IDs (`struct pci_dev`, PCI vendor/device macros).
- `superio_fixup_irq()` is exported for IOSAPIC-side integration.

Risks/study notes:
- Header assumes specific multifunction device layout.
- `is_superio_device()` encodes a narrow supported device set; unsupported NS variants will be ignored.

## `sources/bpf-next/arch/parisc/include/asm/switch_to.h`
Purpose: exposes task switch primitive.

Important symbols/configuration:
- `_switch_to(prev, next)` extern returns previous task pointer.
- `switch_to(prev, next, last)` wraps `_switch_to`.

Dependencies/integration:
- Used by scheduler/context-switch code.
- Implemented in assembly (`entry.S` contains `_switch_to`).

Risks/study notes:
- Very thin wrapper; correctness depends entirely on assembly implementation and register/save-area conventions.

## `sources/bpf-next/arch/parisc/include/asm/syscall.h`
Purpose: PA-RISC syscall register mapping helpers for tracing/audit/seccomp and generic syscall code.

Important symbols/configuration:
- Syscall number is in `regs->gr[20]`.
- Arguments map from `gr[26]..gr[21]` in reverse array order.
- Return/error is in `gr[28]`.
- `syscall_get_arch()` selects `AUDIT_ARCH_PARISC` vs `AUDIT_ARCH_PARISC64` depending on compat state.

Dependencies/integration:
- Depends on `struct pt_regs`, audit constants, compat helpers, `IS_ERR_VALUE`.
- Feeds generic syscall tracing/audit code.

Risks/study notes:
- Register numbering is architecture ABI contract.
- `syscall_rollback()` is a no-op here; retry/rollback semantics are not implemented in arch code.

## `sources/bpf-next/arch/parisc/include/asm/text-patching.h`
Purpose: declarations for live kernel text patching.

Important symbols/configuration:
- `patch_text()` / `patch_text_multiple()` stop-machine patch APIs.
- `__patch_text()` / `__patch_text_multiple()` assume machine already stopped.

Dependencies/integration:
- Used by alternatives, kgdb, jump labels, tracing, or other runtime patchers.

Risks/study notes:
- Distinction between stopped and non-stopped variants is safety-critical.
- Header provides no barriers or cache/TLB semantics; callers depend on implementation correctness.

## `sources/bpf-next/arch/parisc/include/asm/thread_info.h`
Purpose: defines minimal PA-RISC `thread_info`, stack sizing, and thread-flag bit assignments.

Important symbols/configuration:
- `struct thread_info` has `flags`, `preempt_count`, and `cpu` under `CONFIG_SMP`.
- `THREAD_SIZE_ORDER` differs with `CONFIG_IRQSTACKS`.
- Flag bits include syscall tracing, signal pending, resched, compat, seccomp, single/block step.
- `_TIF_USER_WORK_MASK` and `_TIF_SYSCALL_TRACE_MASK` aggregate hot-path checks.
- `is_32bit_task()` depends on `CONFIG_64BIT` and `CONFIG_COMPAT`.

Dependencies/integration:
- Used heavily by assembly entry/return paths and scheduler/preemption code.

Risks/study notes:
- Bit numbers are consumed by assembly; `asm-offsets.c` converts some to PA bitmap numbering.
- Stack size changes have wide fallout, called out explicitly in comments.

## `sources/bpf-next/arch/parisc/include/asm/timex.h`
Purpose: simple cycle-counter access for PA-RISC.

Important symbols/configuration:
- `CLOCK_TICK_RATE` is `1193180`.
- `cycles_t` is `unsigned long`.
- `get_cycles()` returns `mfctl(16)`.

Dependencies/integration:
- Depends on special instruction accessor `mfctl`.
- Used by timing/profiling code.

Risks/study notes:
- Counter width tracks native `unsigned long`; 32-bit wrap behavior differs from 64-bit.
- Assumes control register 16 is suitable as cycle source.

## `sources/bpf-next/arch/parisc/include/asm/tlb.h`
Purpose: arch hooks for generic TLB teardown freeing.

Important symbols/configuration:
- `__pmd_free_tlb()` exists only for 3-level page tables.
- `__pte_free_tlb()` removes page-table descriptors via `tlb_remove_ptdesc()`.

Dependencies/integration:
- Extends `asm-generic/tlb.h`.
- Couples PA-RISC page-table storage to generic MM TLB gather APIs.

Risks/study notes:
- Freeing uses ptdesc conversion helpers; layout assumptions must match page-table allocator internals.

## `sources/bpf-next/arch/parisc/include/asm/tlbflush.h`
Purpose: PA-RISC TLB flush API and policy wrappers.

Important symbols/configuration:
- Declares `flush_tlb_all()`, `flush_tlb_all_local()`, `__flush_tlb_range()`.
- `flush_tlb_range()` pulls `space_id` from `vma->vm_mm->context`.
- `flush_tlb_mm()` currently always falls back to full TLB flush under active configuration.
- `flush_tlb_page()` delegates to `purge_tlb_entries()`.

Dependencies/integration:
- Depends on MM/context code and current-task state.
- Range flushing implementation lives in `cache.c`.

Risks/study notes:
- Comments explicitly note alternative context-switch-based strategy is broken.
- `BUG_ON(mm == &init_mm)` documents unsupported kernel-mm usage.

## `sources/bpf-next/arch/parisc/include/asm/topology.h`
Purpose: CPU topology glue.

Important symbols/configuration:
- If `CONFIG_GENERIC_ARCH_TOPOLOGY`, includes generic topology support.
- Otherwise provides empty stubs for topology init/store/reset.

Dependencies/integration:
- Ends by including `asm-generic/topology.h`.

Risks/study notes:
- Mostly a configuration switchboard; typo in footer comment (`_ASM_ARM_TOPOLOGY_H`) is harmless but stale.

## `sources/bpf-next/arch/parisc/include/asm/traps.h`
Purpose: trap/fault interface declarations.

Important symbols/configuration:
- `PARISC_ITLB_TRAP` fixed at 6.
- Declares fatal helpers (`parisc_terminate`, `die_if_kernel`) and page-fault helpers (`parisc_acctyp`, `trap_name`, `do_page_fault`, `handle_nadtlb_fault`).

Dependencies/integration:
- Shared between assembly entry paths and C trap/fault handlers.

Risks/study notes:
- Trap code numbers are architecture-defined; comments explicitly forbid changing ITLB trap value.

## `sources/bpf-next/arch/parisc/include/asm/uaccess.h`
Purpose: low-level user/kernel memory access primitives with PA-RISC fault-table handling.

Important symbols/configuration:
- Defines `get_user`/`put_user` aliases to arch macros.
- `__get_user_internal()` and `__put_user_internal()` dispatch on access size 1/2/4/8.
- Inline asm uses `ASM_EXCEPTIONTABLE_ENTRY_EFAULT` fixups.
- Separate 32-bit 64-bit-load/store helpers (`__get_user_asm64`, `__put_user_asm64`) on non-64-bit kernels.
- Declares higher-level helpers: `strncpy_from_user`, `lclear_user`, `strnlen_user`, `raw_copy_{to,from}_user`.

Dependencies/integration:
- Depends on page/cache/extable/pgtable definitions and segment register constants (`SR_USER`, `SR_KERNEL`).
- Central to copy_to/from_user, nofault probing, and fault recovery.

Risks/study notes:
- Extremely ABI- and instruction-sensitive; size switch default hits `BUILD_BUG()`.
- Comments note unusual GCC aliasing/clobber strategy for store macros.
- `__probe_user_internal()` adds a post-load probe step, so successful load does not guarantee safe user accessibility until that probe passes.

## `sources/bpf-next/arch/parisc/include/asm/ucontext.h`
Purpose: user-visible signal/ucontext container.

Important symbols/configuration:
- `struct ucontext` contains flags, link, `stack_t`, `sigcontext`, and `sigset_t`.

Dependencies/integration:
- Couples `sigcontext` and signal-stack types for signal delivery/return ABI.

Risks/study notes:
- Layout is user ABI; changing field order would break signal frame compatibility.

## `sources/bpf-next/arch/parisc/include/asm/unistd.h`
Purpose: kernel-side syscall helper macros and arch syscall feature selection.

Important symbols/configuration:
- Maps `__NR_Linux_syscalls` to generated `__NR_syscalls`.
- Defines inline userspace-style syscall asm helpers `syscall0`..`syscall5` via `K_INLINE_SYSCALL`.
- PIC save/restore around syscall uses `%r4` to preserve `%r19`.
- Enumerates many `__ARCH_WANT_*` feature toggles for generic syscall table selection.

Dependencies/integration:
- Depends on uapi syscall numbers and PA-RISC calling convention.

Risks/study notes:
- Register/clobber list is subtle and architecture-specific.
- Only up to 5 wrapper macros exposed here despite internal support patterns for 6 args.

## `sources/bpf-next/arch/parisc/include/asm/unwind.h`
Purpose: unwind table metadata and unwinder API for backtracing.

Important symbols/configuration:
- `MAX_UNWIND_ENTRIES` is 30.
- `struct unwind_table_entry` is a dense bitfield format matching PA-RISC ABI unwind descriptors.
- `struct unwind_table` stores registration metadata.
- `struct unwind_frame_info` tracks current/previous SP/IP and task context.
- Declares registration and stepping APIs.

Dependencies/integration:
- Used by stacktrace, exception unwinding, blocked-task tracing.

Risks/study notes:
- Bitfield layout is ABI-derived and compiler-layout-sensitive.
- Backtrace depth is capped.
- Header only exposes SP/IP/RP/R31, not full register-state recovery.

## `sources/bpf-next/arch/parisc/include/asm/vdso.h`
Purpose: vDSO symbol address helpers and version metadata.

Important symbols/configuration:
- Includes generated offset headers for 32-bit and/or 64-bit vDSO.
- `VDSO64_SYMBOL(tsk, name)` / `VDSO32_SYMBOL(tsk, name)` compute symbol addresses from `mm->context.vdso_base`.
- `VDSO_LBASE` is 0.
- `VDSO_VERSION_STRING` is `LINUX_6.11`.

Dependencies/integration:
- Tied to generated offset headers and per-mm context state.

Risks/study notes:
- Version string is ABI-significant for vDSO consumers.
- 32-bit helper returns `0UL` when unsupported.

## `sources/bpf-next/arch/parisc/include/asm/video.h`
Purpose: PA-RISC video primary-device hook.

Important symbols/configuration:
- Under `CONFIG_STI_CORE && CONFIG_VIDEO`, declares `video_is_primary_device()` and redefines macro to itself.

Dependencies/integration:
- Extends `asm-generic/video.h`.
- Likely used by console/framebuffer driver selection.

Risks/study notes:
- Feature only exists under paired config gates.

## `sources/bpf-next/arch/parisc/include/asm/vmalloc.h`
Purpose: placeholder arch vmalloc header.

Important symbols/configuration:
- No definitions.

Dependencies/integration:
- Exists to satisfy include structure.

Risks/study notes:
- Empty by design; any arch-specific vmalloc behavior must live elsewhere.

## `sources/bpf-next/arch/parisc/include/uapi/asm/Kbuild`
Purpose: declares generated UAPI syscall headers.

Important symbols/configuration:
- `generated-y += unistd_32.h`
- `generated-y += unistd_64.h`

Dependencies/integration:
- Build-system input for exported syscall number headers.

Risks/study notes:
- Missing generated headers would break both kernel headers export and UAPI consumers.

## `sources/bpf-next/arch/parisc/include/uapi/asm/auxvec.h`
Purpose: defines PA-RISC aux vector constants.

Important symbols/configuration:
- `AT_SYSINFO_EHDR` is 33, documenting vDSO base entry.

Dependencies/integration:
- User ABI for ELF loader/runtime.

Risks/study notes:
- Direct ABI constant; must remain stable.

## `sources/bpf-next/arch/parisc/include/uapi/asm/bitsperlong.h`
Purpose: publishes word size to userspace headers.

Important symbols/configuration:
- `__BITS_PER_LONG` is 64 under `__LP64__`, else 32.
- Includes generic follow-on header.

Dependencies/integration:
- Consumed by many UAPI structs for layout branching.

Risks/study notes:
- Affects structure packing across multiple other UAPI headers in this set.

## `sources/bpf-next/arch/parisc/include/uapi/asm/byteorder.h`
Purpose: declares PA-RISC endianness.

Important symbols/configuration:
- Includes `linux/byteorder/big_endian.h`.

Dependencies/integration:
- User/kernel shared endianness contract.

Risks/study notes:
- PA-RISC is exposed here as big-endian.

## `sources/bpf-next/arch/parisc/include/uapi/asm/cachectl.h`
Purpose: UAPI flags for `cacheflush` syscall.

Important symbols/configuration:
- `ICACHE`, `DCACHE`, `BCACHE`.

Dependencies/integration:
- Used by `SYSCALL_DEFINE3(cacheflush, ...)` in `cache.c`.

Risks/study notes:
- Flag ABI must match syscall implementation.

## `sources/bpf-next/arch/parisc/include/uapi/asm/errno.h`
Purpose: PA-RISC errno number assignments.

Important symbols/configuration:
- Includes generic base errnos, then defines PA-RISC/HP-UX-compatible values.
- Includes aliases like `EDEADLOCK`, `ECANCELED`, `EREFUSED`.

Dependencies/integration:
- User ABI and kernel/userspace error-number agreement.

Risks/study notes:
- Numbers intentionally diverge from some other Linux arches due to HP-UX heritage.
- Comment explicitly distinguishes Linux-only vs HP-UX-derived ranges.

## `sources/bpf-next/arch/parisc/include/uapi/asm/fcntl.h`
Purpose: PA-RISC open/fcntl constants.

Important symbols/configuration:
- Defines arch-specific `O_*` bit values and `F_*64`, socket-owner signal ops, lock types.
- Includes generic fcntl header afterward.

Dependencies/integration:
- User ABI for file opening and fcntl behavior.

Risks/study notes:
- Bit allocations must align with kernel syscall handling and libc expectations.

## `sources/bpf-next/arch/parisc/include/uapi/asm/ioctl.h`
Purpose: PA-RISC ioctl encoding constants.

Important symbols/configuration:
- Documents 32-bit ioctl layout and size limitations.
- Sets `_IOC_NONE`, `_IOC_WRITE`, `_IOC_READ`.
- Defers remaining encoding to generic header.

Dependencies/integration:
- Base header for arch ioctl number construction.

Risks/study notes:
- Comments note max parameter size effectively limited to 16 KiB - 1.

## `sources/bpf-next/arch/parisc/include/uapi/asm/ioctls.h`
Purpose: PA-RISC terminal/socket/ioctl number assignments.

Important symbols/configuration:
- Defines many `TC*`, `TIOC*`, `FIO*` values.
- Mixes `_IOR/_IOW/_IOWR`-constructed values with fixed legacy numbers.
- Includes packet-mode and serial constants.

Dependencies/integration:
- Depends on `asm/ioctl.h` encoding.

Risks/study notes:
- Large user ABI surface; values must remain stable.
- Some comments indicate historical/manual numbering quirks.

## `sources/bpf-next/arch/parisc/include/uapi/asm/ipcbuf.h`
Purpose: user ABI for PA-RISC `ipc64_perm`.

Important symbols/configuration:
- Struct mirrors kernel IPC permission state with width/padding choices to keep 32/64-bit compatibility.
- `seq` is `unsigned short` plus padding to normalize size.

Dependencies/integration:
- Used by SysV IPC message/sem/shm UAPI structs.

Risks/study notes:
- Layout compatibility across 32/64-bit is the main concern.

## `sources/bpf-next/arch/parisc/include/uapi/asm/mman.h`
Purpose: PA-RISC mmap/mprotect/madvise/mlock UAPI constants.

Important symbols/configuration:
- Defines `PROT_*`, `MAP_*`, `MS_*`, `MCL_*`, `MADV_*`, and pkey flags.
- Includes arch-specific `MAP_TYPE` mask and legacy compatibility values.

Dependencies/integration:
- Shared with user-space memory-management APIs.

Risks/study notes:
- Constant values are ABI; some flags are arch-specific encodings rather than generic defaults.

## `sources/bpf-next/arch/parisc/include/uapi/asm/msgbuf.h`
Purpose: user ABI for SysV message queue descriptor.

Important symbols/configuration:
- `struct msqid64_ds` branches layout on `__BITS_PER_LONG`.
- Preserves extra padding/unusued slots for compatibility.

Dependencies/integration:
- Uses `ipc64_perm` and bitness header.

Risks/study notes:
- Timestamp high/low split on 32-bit is easy to mishandle in compat paths.

## `sources/bpf-next/arch/parisc/include/uapi/asm/pdc.h`
Purpose: large UAPI surface for PA-RISC firmware/PDC interfaces and firmware-described data structures.

Important symbols/configuration:
- Enumerates PDC return codes and major call numbers/options (`PDC_MODEL`, `PDC_CACHE`, `PDC_MEM`, `PDC_PCI_*`, etc.).
- Defines firmware/device-path structs (`hardware_path`, `pdc_module_path`, `pz_device`, `zeropage`).
- Defines firmware result/config structs: cache/TLB info, IODC, BTLB, memory tables, system map, reloc, TOD, PIM/TOC, firm-test blocks.
- Includes CPU ID constants and page-zero offsets.

Dependencies/integration:
- Central contract between kernel and PA-RISC firmware.
- Consumed by platform init, cache discovery, device inventory, QEMU firmware dumping, and exception handling.

Risks/study notes:
- This is highly ABI-sensitive and mixes 32/64-bit structures.
- Several structs rely on bitfields and alignment attributes; compiler layout matters.
- Comments explicitly mention hversion-dependent or incomplete behavior in places.

## `sources/bpf-next/arch/parisc/include/uapi/asm/perf_regs.h`
Purpose: enumerates user-visible PA-RISC register IDs for perf sampling.

Important symbols/configuration:
- `enum perf_event_parisc_regs` covers GRs, SRs, IAOQ/IASQ, and selected control registers.
- `PERF_REG_PARISC_MAX` terminator.

Dependencies/integration:
- Used by perf register sampling and userspace perf tooling.

Risks/study notes:
- Register ordering is ABI-visible to perf userspace.

## `sources/bpf-next/arch/parisc/include/uapi/asm/posix_types.h`
Purpose: PA-RISC additions/overrides for POSIX type definitions.

Important symbols/configuration:
- On non-LP64, defines `__kernel_mode_t` as `unsigned short`.
- Defines `__kernel_ipc_pid_t`, `__kernel_off64_t`, `__kernel_ino64_t`.
- Includes generic posix types.

Dependencies/integration:
- Used transitively by many UAPI structs.

Risks/study notes:
- Width choices here shape layout of IPC, stat, signal, and other exported structs.

## `sources/bpf-next/arch/parisc/include/uapi/asm/ptrace.h`
Purpose: PA-RISC ptrace and register-state UAPI.

Important symbols/configuration:
- `struct pt_regs` documents syscall-stack register layout; comments warn GDB/strace depend on offsets.
- `struct user_regs_struct` is the modern user-visible GPR state for `NT_PRSTATUS` / `PTRACE_GETREGS`.
- `struct user_fp_struct` covers FP regs.
- Defines ptrace op numbers such as `PTRACE_SINGLEBLOCK`, `PTRACE_GETREGS`, `PTRACE_SETREGS`.

Dependencies/integration:
- Used by ptrace, ELF core notes, audit/perf register mapping.

Risks/study notes:
- Comments explicitly mark `pt_regs` layout as compatibility-sensitive.
- Any offset change breaks tooling.

## `sources/bpf-next/arch/parisc/include/uapi/asm/sembuf.h`
Purpose: user ABI for SysV semaphores.

Important symbols/configuration:
- `struct semid64_ds` with 32/64-bit timestamp layout split and padding.

Dependencies/integration:
- Uses `ipc64_perm`.

Risks/study notes:
- Another compat-layout-sensitive IPC structure.

## `sources/bpf-next/arch/parisc/include/uapi/asm/setup.h`
Purpose: exposes command-line size limit.

Important symbols/configuration:
- `COMMAND_LINE_SIZE` is 1024.

Dependencies/integration:
- Boot/setup ABI/shared headers.

Risks/study notes:
- Small but user-visible boot parameter limit contract.

## `sources/bpf-next/arch/parisc/include/uapi/asm/shmbuf.h`
Purpose: user ABI for SysV shared memory.

Important symbols/configuration:
- `struct shmid64_ds` with 32/64-bit timestamp split and padding.
- `struct shminfo64` export.

Dependencies/integration:
- Uses IPC and POSIX base types.

Risks/study notes:
- Same compat-layout sensitivity as other SysV IPC headers.

## `sources/bpf-next/arch/parisc/include/uapi/asm/sigcontext.h`
Purpose: PA-RISC signal-context ABI.

Important symbols/configuration:
- Flags `PARISC_SC_FLAG_ONSTACK`, `PARISC_SC_FLAG_IN_SYSCALL`.
- `struct sigcontext` stores flags, GPRs, FPRs, IASQ/IAOQ, SAR.

Dependencies/integration:
- Embedded in `ucontext` and signal frames.

Risks/study notes:
- User ABI for signal delivery/return; layout stability is critical.

## `sources/bpf-next/arch/parisc/include/uapi/asm/signal.h`
Purpose: PA-RISC signal-number and signal-frame UAPI.

Important symbols/configuration:
- Defines signal numbers 1..31, real-time range, `SA_*` flags, alt-stack sizes.
- Declares `sigset_t`, `old_sigset_t`, and `stack_t`.

Dependencies/integration:
- Used by signal syscalls, libc, and signal-frame code.

Risks/study notes:
- Signal numbers and `sigset_t` width are user ABI.
- `SIGSYS` and `SIGUNUSED` alias 31.

## `sources/bpf-next/arch/parisc/include/uapi/asm/socket.h`
Purpose: PA-RISC socket option UAPI.

Important symbols/configuration:
- Defines `SOL_SOCKET` and many `SO_*` / `SCM_*` values.
- Provides time32/time64-sensitive remapping for timestamp/timeo options in userspace based on bitness/type sizes.

Dependencies/integration:
- Includes `asm/sockios.h` and POSIX types.

Risks/study notes:
- The conditional macros for old/new timestamp/timeo options are ABI-compat logic; easy area for libc/kernel mismatch.

## `sources/bpf-next/arch/parisc/include/uapi/asm/stat.h`
Purpose: PA-RISC `stat`/`stat64` user ABI.

Important symbols/configuration:
- `struct stat` uses 32-bit dev/inode/size-era layout with many reserved/spare fields.
- `struct stat64` provides larger fields but still preserves legacy shaping.
- `STAT_HAVE_NSEC` advertises nanosecond timestamps.

Dependencies/integration:
- Used by stat-family syscalls and libc ABI translation.

Risks/study notes:
- Comment explicitly notes 32-bit userspace expectations drive layout.
- Field order and widths are compatibility-critical.

## `sources/bpf-next/arch/parisc/include/uapi/asm/statfs.h`
Purpose: PA-RISC `statfs` word-size selection.

Important symbols/configuration:
- Sets `__statfs_word` to `long` before including generic header.

Dependencies/integration:
- Shapes exported `statfs` layout.

Risks/study notes:
- Minimal header, but width choice matters for UAPI structure layout.

## `sources/bpf-next/arch/parisc/include/uapi/asm/termbits.h`
Purpose: PA-RISC termios UAPI.

Important symbols/configuration:
- Defines `tcflag_t`, `NCCS`, `termios`, `termios2`, `ktermios`.
- Exposes control-character indexes and many `c_iflag`, `c_oflag`, `c_cflag`, `c_lflag` bit values and baud constants.

Dependencies/integration:
- Includes generic common termbits definitions.

Risks/study notes:
- Terminal struct layouts and bit values are user ABI and affect tty/ioctl paths directly.

## `sources/bpf-next/arch/parisc/include/uapi/asm/unistd.h`
Purpose: UAPI syscall-number include switch.

Important symbols/configuration:
- Includes `asm/unistd_64.h` or `asm/unistd_32.h` based on `__LP64__`.
- Defines `LINUX_GATEWAY_ADDR` as `0x100`.

Dependencies/integration:
- User ABI syscall number source.
- `LINUX_GATEWAY_ADDR` ties into syscall gateway/entry conventions.

Risks/study notes:
- Gateway address is architecture ABI and referenced in low-level syscall/return logic.

## `sources/bpf-next/arch/parisc/install.sh`
Purpose: `make install` helper for PA-RISC kernels.

Important symbols/configuration:
- Chooses install basename `vmlinuz` vs `vmlinux` by source filename.
- Rotates previous kernel/System.map to `.old`.
- Writes kernel via `cat` and map via `cp`.

Dependencies/integration:
- Shell-side deployment helper; no build logic beyond file naming.

Risks/study notes:
- Unquoted positional parameters make whitespace in paths unsafe.
- No bootloader update logic; only copies files.

## `sources/bpf-next/arch/parisc/kernel/Makefile`
Purpose: build composition for `arch/parisc/kernel`.

Important symbols/configuration:
- Core object list includes entry, traps, firmware, signal, unwind, patch, vdso, etc.
- Removes ftrace instrumentation from selected low-level objects.
- Config-gated objects for SMP, PCI, modules, compat 32-bit, audit, perf, topology, jump label, kprobes, kexec, vdso32/vdso64.

Dependencies/integration:
- Central link-time composition and per-object flag control.

Risks/study notes:
- Low-level objects excluded from ftrace indicate recursion/safety concerns.
- `obj64-y` compat audit hook only builds under 64-bit audit.

## `sources/bpf-next/arch/parisc/kernel/alternative.c`
Purpose: runtime application of PA-RISC alternative instruction patches.

Important symbols/configuration:
- Boot param `no-alternatives` disables non-`ALT_COND_ALWAYS` replacements.
- `apply_alternatives()` computes `cond_check` from CPU count, cache presence, QEMU, split-TLB, and I/O-PDIR FDC capability.
- Special handling:
  - `INSN_PxTLB` may become `pdtlb,l` by setting bit 10 on PA2.0+.
  - Multi-instruction NOP replacement becomes a branch-over-NOP block for long spans.
  - Negative `len` means copy a replacement instruction block from a relative source.
- `apply_alternatives_all()` temporarily makes kernel text writable, applies boot-time patches, and disables static keys for absent caches.

Dependencies/integration:
- Depends on `struct alt_instr`, cache info, CPU feature globals, static keys, kernel text write toggling.

Risks/study notes:
- Writes directly into kernel text; safety depends on text RW window and post-patch coherency handled elsewhere.
- Relative address arithmetic on `orig_offset` / `replacement` is fragile and tightly format-dependent.

## `sources/bpf-next/arch/parisc/kernel/asm-offsets.c`
Purpose: generates assembly-visible offsets/constants from C types.

Important symbols/configuration:
- Emits offsets for `task_struct`, nested `pt_regs`, `thread_info`, signal frames, `pdc_cache_info`, page-table geometry, hugepage size, and `NUM_PDC_RESULT`.
- `align_frame()` includes frame overhead in exported `PT_SZ_ALGN`.
- Exports PA bitmap positions for `TIF_BLOCKSTEP`, `TIF_SINGLESTEP`, `TIF_32BIT`.

Dependencies/integration:
- Consumed by assembly (`entry.S` includes generated `asm-offsets.h`).
- Depends on many struct definitions and config branches, including compat signal frames.

Risks/study notes:
- This file is the C/assembly contract generator; any stale generated header breaks low-level code badly.
- Especially important for `entry.S` register save/restore correctness.

## `sources/bpf-next/arch/parisc/kernel/audit.c`
Purpose: registers PA-RISC syscall audit classes and syscall classification.

Important symbols/configuration:
- Builds native class arrays from generic audit include fragments.
- `audit_classify_arch()` treats 32-bit compat arch as alternate class set when enabled.
- `audit_classify_syscall()` special-cases `open`, `openat`, `execve`, `openat2`, otherwise returns compat/native default.
- `audit_classes_init()` registers both compat and native class arrays via `__initcall`.

Dependencies/integration:
- Depends on generic audit subsystem and syscall numbers.

Risks/study notes:
- Uses compile-time generated class tables; syscall-number drift would affect classification.
- Compat/native distinction is narrow: only `AUDIT_ARCH_PARISC` maps to compat path.

## `sources/bpf-next/arch/parisc/kernel/cache.c`
Purpose: main PA-RISC cache/TLB management implementation, including coherency handling, cache flush policies, vmap flushing, and `cacheflush` syscall.

Important symbols/configuration:
- Global state: `split_tlb`, `dcache_stride`, `icache_stride`, `cache_info`, optional `btlb_info`, static keys `parisc_has_*`.
- `parisc_cache_init()` queries firmware cache info, detects split TLBs, computes flush strides, warns about unsupported aliasing mode.
- `disable_sr_hashing()` selects instruction sequence by CPU type and verifies space-ID hashing disabled via PDC.
- `__flush_cache_page()` flushes TLB first, then D-cache and optionally I-cache for executable mappings.
- `flush_dcache_folio()` handles mapping-aware alias-safe flushing and logs inequivalent aliases for shared mappings.
- Threshold logic:
  - `parisc_cache_flush_threshold` defaults to heuristic based on D-cache size and CPU count.
  - `parisc_tlb_flush_threshold` computed from measured or heuristic timings.
- Implements MM flush APIs: `flush_cache_mm`, `flush_cache_range`, `flush_cache_page`, `flush_cache_vmap`, `flush_cache_vunmap`, kernel vmap range helpers.
- `__flush_tlb_range()` uses full flush above threshold, else broadcasts per-page `pdtlb`/`pitlb`.
- `SYSCALL_DEFINE3(cacheflush)` flushes user D/I cache lines via inline asm loops and exception tables.

Dependencies/integration:
- Central integration point with firmware (`pdc_cache_info`, capabilities), MM (`vma`, `folio`, PTE walking), TLB routines, assembly helpers in `pacache.S`, static keys, SMP IPI helpers, and UAPI `cachectl` flags.

Risks/study notes:
- Many paths are guarded by `parisc_requires_coherency()`; aliasing vs coherent-cache machines behave differently.
- Several operations warn or degrade when IRQs are disabled on SMP, showing hard constraints around broadcast flushes.
- Some helper comments explicitly note inability to safely handle certain vmalloc/vmap physical-address recovery cases.
- `CONFIG_FLUSH_PAGE_ACCESSED` is disabled with a comment about possible random segfault risk.

## `sources/bpf-next/arch/parisc/kernel/compat_audit.c`
Purpose: exports compat 32-bit syscall audit class tables.

Important symbols/configuration:
- Defines `parisc32_{dir,chattr,write,read,signal}_class[]` from generic audit fragments.

Dependencies/integration:
- Registered by `audit.c` when `CONFIG_COMPAT` is enabled.

Risks/study notes:
- Pure data object file; depends entirely on generic include fragments matching 32-bit syscall numbering.

## `sources/bpf-next/arch/parisc/kernel/drivers.c`
Purpose: PA-RISC platform bus/device discovery, tree construction, driver registration, hardware-path conversion, and diagnostic/QEMU export helpers.

Important symbols/configuration:
- Exports `hppa_dma_ops`.
- Maintains `root` device for `parisc` bus.
- Driver side:
  - `match_device()` matches `parisc_device_id` fields with wildcard support.
  - `register_parisc_driver()` guards duplicate registration and installs bus callbacks.
  - `count_parisc_driver()` counts matching devices for sizing heuristics.
- Device tree side:
  - Creates synthetic/placeholder tree nodes via `create_tree_node()` / `alloc_tree_node()`.
  - `alloc_pa_dev()` probes firmware IODC, fills hardware IDs, HPA resource range, device name, and reserves IOMEM.
  - `hwpath_to_device()` and `device_to_hwpath()` translate between device tree and PA firmware hardware paths.
  - `get_node_path()` and `print_*_hwpath()` serialize paths for parisc and PCI devices.
- Bus walking:
  - `walk_native_bus()` probes 64 possible native-device slots at `0x1000` spacing.
  - `walk_lower_bus()` and `walk_central_bus()` recurse through bus converters / central bus.
- Sysfs/bus integration:
  - Defines `parisc_bus_type`, modalias generation, uevent env vars, device attributes (`irq`, `hw_type`, `hversion`, etc.).
- Debug/QEMU helpers print firmware/device tables.

Dependencies/integration:
- Interacts with PDC firmware, platform hardware descriptions, Linux device model, PCI device tree, I/O resource management, and DMA ops.

Risks/study notes:
- Comments call out topology oddities and discovery order hazards; this code compensates for irregular firmware enumeration.
- Native bus probing may discover devices firmware did not expose, including possibly unwanted/ghost devices.
- Resource-size guess for graphics HPAs is explicitly heuristic.
- `register_parisc_device()` currently does almost nothing beyond already-bound check; actual driver binding relies on generic bus matching.

## `sources/bpf-next/arch/parisc/kernel/entry.S`
Purpose: core PA-RISC low-level entry/exit assembly for traps, interrupts, syscalls, context switch, TLB miss handlers, ftrace hooks, and stack switching.

Important symbols/configuration:
- Defines fault vectors (`fault_vector_20`, optional `fault_vector_11`) with per-trap handlers.
- `_switch_to` saves callee registers/FPRs, swaps kernel stack and saved KPC/KSP, then restores next task.
- `intr_save`, `intr_extint`, `intr_return`, `syscall_exit`, `syscall_exit_rfi` implement full exception/syscall lifecycle.
- TLB miss macros:
  - `get_pgd`, `space_check`, `L2_ptep`, `L3_ptep`, `ptl_lock`, `ptl_unlock`, `make_insert_tlb`, alias-region handling.
  - Separate 32-bit/64-bit and PA1.1/PA2.0 paths for ITLB/DTLB/non-access/dirty-bit faults.
- Uses `__ARCH_SPIN_LOCK_UNLOCKED_VAL` in page-table lock release path.
- Gateway/syscall wrappers for `clone`, `clone3`, `fork`, `vfork`, `sys_rt_sigreturn`.
- Ftrace/mcount/dynamic-ftrace/function-graph-tracer entry stubs are present under config gates.
- `call_on_stack` switches to a provided stack and invokes a function.
- `get_register` / `set_register` helper tables support non-access TLB emulation paths.

Dependencies/integration:
- Consumes generated offsets from `asm-offsets.h`, thread flags, trap codes, cache constants, syscall numbers, TLB/page-table format constants, and many C entry points (`handle_interruption`, `schedule`, `do_notify_resume`, `preempt_schedule_irq`, `ftrace_*`).

Risks/study notes:
- This is the tightest C/assembly ABI boundary in the subset.
- Many code paths differ by `CONFIG_64BIT`, `CONFIG_PGTABLE_LEVELS`, `CONFIG_TLB_PTLOCK`, tracing, preemption, and SMP.
- Comments document subtle semantics:
  - shadowed vs non-shadowed registers across `rfir`
  - need for exact post-TLB-insert pipeline spacing
  - gateway-page exception to normal space checks
  - syscall vs interrupt return distinctions for signals and ptrace
- Small changes to register save order, bit positions, or generated offsets will cause silent corruption rather than clean build failures.
