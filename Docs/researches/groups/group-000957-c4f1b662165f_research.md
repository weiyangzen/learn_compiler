## `sources/bpf-next/arch/xtensa/include/asm/pgtable.h`
Purpose: Xtensa MMU/noMMU page-table contract. Key symbols: folded 2-level layout (`PGDIR_SHIFT`, `PTRS_PER_*`), PTE bit encoding (`_PAGE_*`, `PAGE_*`), swap encoding helpers, TLB/cache hooks (`update_pte`, `update_mmu_*`). Dependencies: Xtensa cache/MMU geometry from `page.h`, `kmem_layout.h`, `XCHAL_*`. Integration role: core arch MM, fault, swap, and TLB code rely on these exact encodings and assembler helpers. Risks/study notes: hardware-version split for `_PAGE_NONE`/`pte_present`, aliasing-sensitive `_PAGE_DIRECTORY`, and the software-maintained dirty/young/write state are easy sources of subtle faults.

## `sources/bpf-next/arch/xtensa/include/asm/platform.h`
Purpose: declares early/board hooks (`platform_init`, `platform_setup`, `platform_idle`, `platform_calibrate_ccount`, `cpu_reset`). Dependencies: boot tags via `bp_tag_t`. Integration role: setup, idle, clock calibration, and reset paths call into platform code through this narrow ABI. Risks/study notes: almost entirely interface-only; behavior depends on platform overrides.

## `sources/bpf-next/arch/xtensa/include/asm/processor.h`
Purpose: CPU/ABI process model header. Key symbols: `TASK_SIZE`, fake exception causes, interrupt level helpers, `thread_struct`, `USER_PS_VALUE`, `start_thread`, return-address conversion macros, special-register accessors. Dependencies: variant/core config, ptrace/register layouts, ABI selection (`WINDOWED` vs `CALL0`). Integration role: thread creation, exception setup, context switching, and low-level register access all share these definitions. Risks/study notes: windowed-ABI address reconstruction and `start_thread` state initialization are correctness-critical for exec/signal/ptrace.

## `sources/bpf-next/arch/xtensa/include/asm/ptrace.h`
Purpose: kernel-facing saved-register layout. Key symbols: `struct pt_regs`, `task_pt_regs`, `user_mode`, `return_pointer`, syscall trace hooks. Dependencies: coprocessor/core optional state and stack layout constants. Integration role: exception entry/exit, syscall tracing, stack walking, ptrace, and signal delivery all consume this exact frame shape. Risks/study notes: comments note kernel exception frames only save 16 regs; consumers must respect that partial-save model.

## `sources/bpf-next/arch/xtensa/include/asm/regs.h`
Purpose: numeric definitions for special registers and bitfields. Key symbols: `SREG_*`, `EXCCAUSE_*`, `PS_*`, `DBREAKC_*`, `DEBUGCAUSE_*`. Dependencies: none beyond Xtensa ISA expectations. Integration role: shared by assembly and C for exception decoding, debug/breakpoint control, and PS manipulation. Risks/study notes: these constants are ABI-like; bad values break assembly/C agreement immediately.

## `sources/bpf-next/arch/xtensa/include/asm/seccomp.h`
Purpose: maps Xtensa into generic seccomp/audit. Key symbols: `SECCOMP_ARCH_NATIVE`, `SECCOMP_ARCH_NATIVE_NR`, `SECCOMP_ARCH_NATIVE_NAME`. Integration role: seccomp and audit identify Xtensa syscalls through these defines. Risks/study notes: tiny but ABI-visible to seccomp filters.

## `sources/bpf-next/arch/xtensa/include/asm/sections.h`
Purpose: declares linker-generated vector/XIP section bounds. Dependencies: `CONFIG_VECTORS_ADDR`, `CONFIG_SECONDARY_RESET_VECTOR`, `CONFIG_XIP_KERNEL`. Integration role: startup/vector/XIP code can reference section ranges without hardcoding addresses. Risks/study notes: declaration-only; correctness depends on linker script symbol emission.

## `sources/bpf-next/arch/xtensa/include/asm/serial.h`
Purpose: arch shim to platform serial definitions. Integration role: serial users include a stable arch header while platform supplies actual config. Risks/study notes: no local logic.

## `sources/bpf-next/arch/xtensa/include/asm/shmparam.h`
Purpose: defines shared-memory low-bound alignment. Key symbol: `SHMLBA = max(PAGE_SIZE, DCACHE_WAY_SIZE)`. Integration role: SysV SHM mappings honor cache-alias constraints. Risks/study notes: directly tied to Xtensa aliasing behavior.

## `sources/bpf-next/arch/xtensa/include/asm/signal.h`
Purpose: kernel signal header wrapper. Key symbol: `__ARCH_HAS_SA_RESTORER`; includes `sigcontext`. Integration role: advertises arch-specific signal-restorer support to generic signal code. Risks/study notes: mostly glue to UAPI/kernel signal context types.

## `sources/bpf-next/arch/xtensa/include/asm/smp.h`
Purpose: Xtensa SMP declarations. Key symbols: `raw_smp_processor_id`, `start_info`, IPI APIs, secondary CPU bringup/hotplug hooks. Integration role: CPU startup, cross-call IPIs, and hotplug paths depend on these entry points. Risks/study notes: only present under `CONFIG_SMP`; ownership and startup stack handoff are elsewhere.

## `sources/bpf-next/arch/xtensa/include/asm/spinlock.h`
Purpose: pulls in qspinlock/qrwlock and defines `smp_mb__after_spinlock`. Integration role: arch spinlock front door for generic locking code. Risks/study notes: minimal wrapper.

## `sources/bpf-next/arch/xtensa/include/asm/spinlock_types.h`
Purpose: exposes generic qspinlock/qrwlock type definitions and blocks direct misuse. Integration role: type-level half of locking ABI. Risks/study notes: thin include-guarded wrapper.

## `sources/bpf-next/arch/xtensa/include/asm/stackprotector.h`
Purpose: Xtensa stack-canary bootstrap. Key symbols: global `__stack_chk_guard`, `boot_init_stack_canary()`. Integration role: early boot seeds both task-local and global canary expected by GCC SSP. Risks/study notes: comment notes SMP limitation: no per-task global guard model.

## `sources/bpf-next/arch/xtensa/include/asm/stacktrace.h`
Purpose: stackframe abstraction and backtrace APIs. Key symbols: `struct stackframe`, `stack_pointer()`, `walk_stackframe`, `xtensa_backtrace_*`. Integration role: perf, debugging, and scheduler diagnostics use these hooks. Risks/study notes: current-task vs remote-task SP sourcing differs; full unwind logic is elsewhere.

## `sources/bpf-next/arch/xtensa/include/asm/string.h`
Purpose: arch string/mem primitives. Key symbols: inline asm `strcpy`/`strncpy`/`strcmp`/`strncmp`; external `mem*`; KASAN non-instrumented overrides. Integration role: low-level libc-like routines, including sanitizer-sensitive paths. Risks/study notes: KASAN/FORTIFY interaction is explicit; inline asm semantics and endianness/register usage matter.

## `sources/bpf-next/arch/xtensa/include/asm/switch_to.h`
Purpose: context-switch API wrapper. Key symbols: `_switch_to`, `switch_to` macro. Integration role: scheduler uses this arch entry point to swap tasks. Risks/study notes: logic lives in assembly implementation.

## `sources/bpf-next/arch/xtensa/include/asm/syscall.h`
Purpose: syscall register ABI helpers. Key symbols: syscall number/value getters/setters, argument register map `{6,3,4,5,8,9}`, `sys_call_table`, special syscall declarations. Integration role: ptrace/seccomp/audit/generic syscall helpers need uniform access to Xtensa pt_regs. Risks/study notes: argument ordering is non-obvious and must match entry assembly exactly.

## `sources/bpf-next/arch/xtensa/include/asm/sysmem.h`
Purpose: declares boot memory init entry points (`bootmem_init`, `zones_init`). Integration role: arch memory bringup calls these from setup code. Risks/study notes: interface-only.

## `sources/bpf-next/arch/xtensa/include/asm/thread_info.h`
Purpose: low-level per-thread state layout. Key symbols: `struct thread_info`, coprocessor save areas, `current_thread_info()`, `TIF_*` flags, `THREAD_SIZE`. Integration role: entry assembly, scheduling, preemption, syscall work, and coprocessor ownership all depend on exact field offsets. Risks/study notes: comments explicitly require assembly offset sync; `current_thread_info()` derives from stack masking.

## `sources/bpf-next/arch/xtensa/include/asm/timex.h`
Purpose: timer source selection and counter access. Key symbols: `LINUX_TIMER`, `LINUX_TIMER_INT`, `ccount_freq`, `get_ccount`, `set_linux_timer`. Integration role: clockevents/timekeeping bind Linux timer to a usable hardware timer/interrupt level. Risks/study notes: hard compile-time failure if no suitable timer exists.

## `sources/bpf-next/arch/xtensa/include/asm/tlb.h`
Purpose: arch TLB helper wrapper. Key symbols: `__pte_free_tlb`, `check_tlb_sanity`. Integration role: generic MM/TLB teardown uses this hook. Risks/study notes: very small; real behavior lives in flush/fault code.

## `sources/bpf-next/arch/xtensa/include/asm/tlbflush.h`
Purpose: TLB probe/invalidate/programming API. Key symbols: local/global flush prototypes, `itlb_probe`/`dtlb_probe`, invalidate helpers, PTEVADDR/ITLBCFG/DTLBCFG writers, debug-only TLB readers. Integration role: page-fault handlers and MMU maintenance use these primitives directly. Risks/study notes: sync requirements (`isync`/`dsync`) are explicit; comments warn some instructions are non-ISA/debug-only.

## `sources/bpf-next/arch/xtensa/include/asm/traps.h`
Purpose: exception/fast-handler declarations and per-CPU exception table definition. Key symbols: `struct exc_table`, `trap_set_handler`, fast handler symbols, `early_trap_init`, `spill_registers`, `struct debug_table`. Integration role: entry code dispatches through this table for early paging, fast exceptions, debug, and IRQ/page-fault routing. Risks/study notes: `EXCSAVE1` points at `exc_table`; handler-slot layout must match assembly offsets.

## `sources/bpf-next/arch/xtensa/include/asm/uaccess.h`
Purpose: user-memory access implementation. Key symbols: `get_user`/`put_user`, inline asm load/store with extable fixups, alignment guards, raw copy helpers, `clear_user`, `strncpy_from_user`, `strnlen_user`. Integration role: syscall, ptrace, and generic copy_to/from_user paths depend on these fault-contained primitives. Risks/study notes: unaligned user accesses are proactively rejected to avoid double-exception/panic paths; inline asm/fixup label coupling is fragile.

## `sources/bpf-next/arch/xtensa/include/asm/unistd.h`
Purpose: kernel-side syscall feature selection. Key symbols: `__ARCH_WANT_*`, `NR_syscalls`. Integration role: generic syscall compatibility code checks these wants. Risks/study notes: compile-time policy only.

## `sources/bpf-next/arch/xtensa/include/asm/vectors.h`
Purpose: computes kernel/vector virtual addresses across MMU variants. Key symbols: `KERNELOFFSET`, `VECBASE_VADDR`, `*_VECTOR_VADDR`, and `#undef` of stale `XCHAL_*` vector constants under VECBASE/MMU v3. Integration role: startup/vector placement code gets canonical addresses here. Risks/study notes: VECBASE/MMU combinations materially change address interpretation.

## `sources/bpf-next/arch/xtensa/include/asm/vermagic.h`
Purpose: module vermagic arch tag. Key symbol: `MODULE_ARCH_VERMAGIC "xtensa-<CORE_ID>"`. Integration role: module loader uses this for compatibility checking. Risks/study notes: ties modules to exact Xtensa core ID.

## `sources/bpf-next/arch/xtensa/include/asm/vmalloc.h`
Purpose: empty placeholder header. Integration role: satisfies include expectations for arch vmalloc hooks. Risks/study notes: no local behavior.

## `sources/bpf-next/arch/xtensa/include/uapi/asm/Kbuild`
Purpose: UAPI header build rules. Key symbols: generate `unistd_32.h`, export generic `ucontext.h`. Integration role: controls installed/generated user headers. Risks/study notes: build-system metadata, not runtime code.

## `sources/bpf-next/arch/xtensa/include/uapi/asm/auxvec.h`
Purpose: empty UAPI auxvec placeholder. Integration role: reserves arch header slot. Risks/study notes: no visible auxvec entries defined here.

## `sources/bpf-next/arch/xtensa/include/uapi/asm/byteorder.h`
Purpose: selects endian-specific Linux byteorder header based on `__XTENSA_EL__`/`__XTENSA_EB__`. Integration role: user/kernel UAPI consumers get correct byteorder macros. Risks/study notes: compile-time error if endianness macro is missing.

## `sources/bpf-next/arch/xtensa/include/uapi/asm/ioctls.h`
Purpose: Xtensa UAPI ioctl number definitions for file/tty/serial interfaces. Integration role: userland ABI header; numbers must remain stable. Risks/study notes: mixes `_IO*`-built values with hardcoded constants for termio/serial compatibility.

## `sources/bpf-next/arch/xtensa/include/uapi/asm/ipcbuf.h`
Purpose: Xtensa UAPI `ipc64_perm` layout. Integration role: SysV IPC ABI between kernel and userspace. Risks/study notes: padding/commentary show layout is compatibility-sensitive.

## `sources/bpf-next/arch/xtensa/include/uapi/asm/mman.h`
Purpose: Xtensa UAPI memory-mapping/protection flags. Integration role: mmap/mprotect/mlock/madvise ABI header. Risks/study notes: comments explicitly say hardware may not fully distinguish read/exec/write despite flag exposure.

## `sources/bpf-next/arch/xtensa/include/uapi/asm/msgbuf.h`
Purpose: UAPI `msqid64_ds` layout with endian-dependent timestamp word ordering. Integration role: SysV message queue ABI. Risks/study notes: big/little-endian split is the main hazard.

## `sources/bpf-next/arch/xtensa/include/uapi/asm/poll.h`
Purpose: poll-event constants wrapper/additions. Key symbols: `POLLWRNORM`, `POLLWRBAND`, `POLLREMOVE`. Integration role: poll/select ABI. Risks/study notes: mostly generic inheritance.

## `sources/bpf-next/arch/xtensa/include/uapi/asm/posix_types.h`
Purpose: Xtensa base POSIX/UAPI scalar types before `asm-generic`. Integration role: userspace-visible type ABI. Risks/study notes: type widths are architecture ABI, not implementation detail.

## `sources/bpf-next/arch/xtensa/include/uapi/asm/ptrace.h`
Purpose: Xtensa ptrace UAPI register numbering and `user_pt_regs` layout. Integration role: strace/gdb/ptrace tooling ABI. Risks/study notes: register numbers and struct layout must match kernel regset/ptrace implementation exactly.

## `sources/bpf-next/arch/xtensa/include/uapi/asm/sembuf.h`
Purpose: UAPI `semid64_ds` layout with endian-conditioned time fields. Integration role: SysV semaphore ABI. Risks/study notes: layout compatibility only; no logic.

## `sources/bpf-next/arch/xtensa/include/uapi/asm/setup.h`
Purpose: exports `COMMAND_LINE_SIZE`. Integration role: userspace/kernel boot-parameter ABI expectations. Risks/study notes: tiny constant header.

## `sources/bpf-next/arch/xtensa/include/uapi/asm/shmbuf.h`
Purpose: UAPI shared-memory descriptors `shmid64_ds`/`shminfo64`. Integration role: SysV SHM ABI. Risks/study notes: comment notes historical padding oddity for big-endian Xtensa.

## `sources/bpf-next/arch/xtensa/include/uapi/asm/sigcontext.h`
Purpose: UAPI signal context frame layout. Key symbols: scalar regs, `sc_a[16]`, `sc_xtregs`. Integration role: signal delivery/restore and libc trampolines consume this format. Risks/study notes: direct user ABI.

## `sources/bpf-next/arch/xtensa/include/uapi/asm/signal.h`
Purpose: Xtensa signal-number and sigaction UAPI. Key symbols: `_NSIG`, signal constants, `SA_RESTORER`, `sigset_t`, `struct sigaction`, `stack_t`. Integration role: core signal ABI for libc and kernel. Risks/study notes: fixed numbering/layout; `SIGRTMIN/MAX` and restorer support are arch-specific.

## `sources/bpf-next/arch/xtensa/include/uapi/asm/sockios.h`
Purpose: socket ioctl UAPI constants. Integration role: networking ioctl ABI. Risks/study notes: compatibility header only.

## `sources/bpf-next/arch/xtensa/include/uapi/asm/stat.h`
Purpose: UAPI `stat` and `stat64` layouts. Integration role: filesystem/stat syscall ABI. Risks/study notes: field widths/order are ABI-critical; `STAT_HAVE_NSEC` advertises nanosecond timestamps.

## `sources/bpf-next/arch/xtensa/include/uapi/asm/swab.h`
Purpose: endian-swap intrinsics using Xtensa asm. Key symbols: `__arch_swab32`, `__arch_swab16`, `__SWAB_64_THRU_32__`. Integration role: optimized byteswap for UAPI/kernel consumers. Risks/study notes: comments document compiler-specific upper-bit hazards for 16-bit swap.

## `sources/bpf-next/arch/xtensa/include/uapi/asm/types.h`
Purpose: Xtensa UAPI base integer helpers and `__XTENSA_UL*` macros. Integration role: shared type/constant formatting across C and assembly. Risks/study notes: tiny but pervasive include.

## `sources/bpf-next/arch/xtensa/include/uapi/asm/unistd.h`
Purpose: Xtensa syscall-number UAPI and `sysxtensa` sub-op ABI. Key symbols: `SYS_XTENSA_*`, include of generated `unistd_32.h`. Integration role: userspace syscall ABI, especially fast arch-specific atomic syscalls. Risks/study notes: argument register mapping in comment must match entry assembly.

## `sources/bpf-next/arch/xtensa/kernel/Makefile`
Purpose: kernel-object list and linker-script postprocessing rules. Key details: conditional objects by config; custom `sed-y` rewrites `vmlinux.lds` so Xtensa `.literal` sections are grouped with `.text` to satisfy `L32R` reach limits. Integration role: build correctness for arch image layout. Risks/study notes: the linker-script rewrite is architecture-specific and easy to break with section-name changes.

## `sources/bpf-next/arch/xtensa/kernel/align.S`
Purpose: fast handlers for unaligned/load-store exceptions. Key symbols: `fast_load_store`, `fast_unaligned`, `fast_unaligned_fixup`, endian-dependent extraction/shifting macros, instruction decode constants. Dependencies: optional MMU/user access, register-frame offsets, exception table fixup slots. Integration role: emulates select misaligned loads/stores in exception context and falls back to normal handlers when unsupported. Risks/study notes: dense instruction decoding, double-exception recovery, and special user-MMU paths make this a high-risk assembly file.

## `sources/bpf-next/arch/xtensa/kernel/asm-offsets.c`
Purpose: emits C-offsetof constants for assembly. Key symbols: `PT_*`, `TASK_*`, `THREAD_*`, `EXC_TABLE_*`, debug/hibernation offsets. Integration role: keeps assembly and C structure layouts synchronized. Risks/study notes: typo `TI_STSTUS` exists in emitted name; consumers must match the emitted symbol, not the intended spelling.

## `sources/bpf-next/arch/xtensa/kernel/coprocessor.S`
Purpose: lazy coprocessor save/load and exception handling. Key symbols: per-CP save/load stubs, jump table, `fast_coprocessor`, `coprocessor_flush`. Dependencies: `thread_info` ownership fields, `exc_table` owner slots, SMP memory-ordering comments. Integration role: enables lazy coprocessor context switching and exception-driven ownership transfer. Risks/study notes: SMP ownership protocol is subtle; barriers pair with C code and must remain consistent.

## `sources/bpf-next/arch/xtensa/kernel/entry.S`
Purpose: central exception, interrupt, syscall, context-switch, hibernation, and fast-path assembly. Key symbols: `user_exception`, `kernel_exception`, `common_exception`, `system_call`, `_switch_to`, `ret_from_fork`, fast syscall handlers, TLB/store fast handlers, debug exception logic. Dependencies: almost every low-level arch header/offset macro. Integration role: this is the Xtensa kernel control-transfer core. Risks/study notes: windowed vs call0 ABI splits, fake-NMI/debug interactions, fixup handlers, and fast paths make it the highest-leverage study target.

## `sources/bpf-next/arch/xtensa/kernel/head.S`
Purpose: primary CPU bootstrap. Key symbols: `_start`, `_startup`, `_SetupMMU`, `start_info`, `swapper_pg_dir`, secondary boot branch, optional hotplug `cpu_restart`. Dependencies: MMU/cache init macros, vector base, SMP/XIP options, boot relocation table. Integration role: earliest architecture bringup before `init_arch`/`start_kernel`. Risks/study notes: assumes loader placed image correctly; cache/MMU/vector ordering is critical.

## `sources/bpf-next/arch/xtensa/kernel/hibernate.c`
Purpose: minimal suspend/hibernate arch hooks. Key symbols: `pfn_is_nosave`, `save_processor_state`, `restore_processor_state`. Integration role: hibernation excludes `__nosave` PFNs and flushes coprocessors before suspend. Risks/study notes: restore hook is empty; functionality depends on generic restore plus saved memory image.

## `sources/bpf-next/arch/xtensa/kernel/hw_breakpoint.c`
Purpose: perf-backed hardware breakpoint/watchpoint management. Key symbols: slot alloc/free, `xtensa_wsr`, install/uninstall hooks, ptrace breakpoint cleanup, `restore_dbreak`, `check_hw_breakpoint`. Dependencies: debug register constants, perf events, per-CPU slot tracking. Integration role: bridges Xtensa IBREAK/DBREAK hardware into generic hw-breakpoint/perf/ptrace frameworks. Risks/study notes: limited to small `XCHAL_NUM_*BREAK`; kernel DBREAK hits are disabled and restored later rather than handled immediately.

## `sources/bpf-next/arch/xtensa/kernel/irq.c`
Purpose: arch IRQ-domain mapping and top-level IRQ dispatch. Key symbols: `do_IRQ`, `xtensa_irq_domain_xlate`, `xtensa_irq_map`, external IRQ numbering helpers, `init_IRQ`, hotplug `migrate_irqs`. Dependencies: OF irqchip init or legacy PIC/MX init, optional SMP IPI init. Integration role: connects Xtensa interrupt type masks to generic IRQ core handlers. Risks/study notes: IRQ type selection is mask-driven; wrong mask/classification changes handler semantics.

## `sources/bpf-next/arch/xtensa/kernel/jump_label.c`
Purpose: runtime patching for static keys. Key symbols: Xtensa `J` encoding constants, `patch_text`, stop-machine synchronization, `arch_jump_label_transform`. Dependencies: I-cache flush/invalidate, SMP stop_machine. Integration role: rewrites NOP/J instructions safely on live systems. Risks/study notes: jump reach is only 128K; encoding differs by endianness.

## `sources/bpf-next/arch/xtensa/kernel/mcount.S`
Purpose: ftrace `mcount` trampoline. Key symbols: `_mcount`, `ftrace_stub`, ABI-specific caller/callee address reconstruction. Integration role: function tracing hooks land here before calling `ftrace_trace_function`. Risks/study notes: windowed vs call0 ABI handling is different; preserving argument registers is mandatory in call0 mode.

## `sources/bpf-next/arch/xtensa/kernel/module.c`
Purpose: Xtensa module relocation processing. Key symbols: opcode decoders for `calln`/`l32r`, `apply_relocate_add`, handling of `R_XTENSA_*`. Dependencies: ELF32 and Xtensa relocation semantics, endianness. Integration role: finalizes loadable module text/data at runtime. Risks/study notes: only select relocation types are supported; FLIX/ALT relocations are rejected, and PC-relative range checks can fail module load.

## `sources/bpf-next/arch/xtensa/kernel/mxhead.S`
Purpose: secondary reset vector bootstrap. Key symbols: `_SecondaryResetVector`, local `_SetupOCD`, optional MMU init, jump to `_startup` with null boot params. Integration role: non-boot CPUs re-enter the common startup path. Risks/study notes: intentionally minimal; depends on shared `_startup` invariants.

## `sources/bpf-next/arch/xtensa/kernel/pci-dma.c`
Purpose: DMA cache-maintenance helpers and uncached mapping conversion. Key symbols: `do_cache_op`, `arch_sync_dma_for_cpu/device`, `arch_dma_prep_coherent`, `arch_dma_set_uncached`. Dependencies: cache flush/invalidate ops, highmem handling, MMU-only bypass alias conversion. Integration role: generic DMA API relies on these arch callbacks. Risks/study notes: noMMU coherent behavior is delegated to platform code; highmem paths iterate page-by-page.

## `sources/bpf-next/arch/xtensa/kernel/pci.c`
Purpose: basic PCI host support helpers. Key symbols: `pcibios_align_resource`, `pcibios_fixup_bus`, `pci_iobar_pfn`. Dependencies: PCI controller bridge data in `sysdata`. Integration role: resource allocation, subordinate-bus setup, and `/proc/bus/pci` mmap translation. Risks/study notes: I/O alignment logic intentionally avoids ISA alias ranges; wrong `sysdata` breaks mmap PFN conversion.

## `sources/bpf-next/arch/xtensa/kernel/perf_event.c`
Purpose: PMU driver for Xtensa perf counters. Key symbols: PMU ERI register addresses, event tables, cache-event mapping, per-CPU counter slots, overflow IRQ handler, `xtensa_pmu` methods. Dependencies: external register access (`get_er`/`set_er`), profiling IRQ, stacktrace callchains. Integration role: integrates Xtensa PMU with generic perf. Risks/study notes: raw config filtering is minimal but rejects “previous counter” select; overflow accounting and period reload logic are central to sampling correctness.

## `sources/bpf-next/arch/xtensa/kernel/platform.c`
Purpose: weak default platform hook implementations. Key symbols: no-op `platform_init/setup`, `platform_idle` uses `waiti 0`, optional default ccount calibration sets 10 MHz fallback. Integration role: supplies safe defaults when board code does not override. Risks/study notes: fallback clock calibration is intentionally crude and logs an error.

## `sources/bpf-next/arch/xtensa/kernel/process.c`
Purpose: process/thread lifecycle and coprocessor ownership management. Key symbols: coprocessor flush/release helpers, `arch_cpu_idle`, `exit_thread`, `flush_thread`, `arch_dup_task_struct`, `copy_thread`, `__get_wchan`, exported `pm_power_off`, SSP guard storage. Dependencies: SMP call-function, ptrace HW breakpoints, ABI-specific stack-frame construction. Integration role: fork/clone/exec/exit/sleep and lazy coprocessor state converge here. Risks/study notes: `copy_thread` has subtle `CLONE_VM` windowed-ABI handling to avoid shared live-window corruption.

## `sources/bpf-next/arch/xtensa/kernel/ptrace.c`
Purpose: ptrace/regset implementation and syscall trace hooks. Key symbols: GPR/TIE regset get/set, old `PTRACE_PEEKUSR/POKEUSR`, HW-breakpoint ptrace support, `arch_ptrace`, `do_syscall_trace_enter/leave`. Dependencies: `user_pt_regs`/`elf_xtregs_t`, coprocessor flush helpers, perf breakpoints, seccomp/audit/tracepoints. Integration role: debugger-facing register ABI and syscall stop logic live here. Risks/study notes: window register rotation when exporting/importing regs is nontrivial; syscall tracing can rewrite `regs->syscall` to `NO_SYSCALL`.

## `sources/bpf-next/arch/xtensa/kernel/s32c1i_selftest.c`
Purpose: early self-test for `S32C1I` atomic compare-and-swap. Key symbols: `probed_compare_swap`, temporary exception handler `do_probed_exception`, `check_s32c1i` early_initcall. Dependencies: trap handler replacement and `scompare1`. Integration role: validates atomic primitive availability/behavior at boot, or warns when hardware lacks it. Risks/study notes: any exception during probe currently panics because such exceptions are unsupported for deployed SMP-safe atomic semantics.
