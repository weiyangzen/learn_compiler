## `sources/bpf-next/arch/nios2/include/asm/irqflags.h`
Purpose: Nios II local interrupt flag helpers built on control-register access. Key symbols are `arch_local_save_flags()`, `arch_local_irq_restore()`, `arch_local_irq_{disable,enable,save}()`, and `STATUS_PIE`; it depends on `RDCTL/WRCTL` and register bit definitions from `asm/registers.h`. Integration is the arch backend for generic irqflag APIs; risk/study note: restore writes the full `CTL_FSTATUS`, not just the interrupt bit, so callers must pass a previously saved status word.

## `sources/bpf-next/arch/nios2/include/asm/kgdb.h`
Purpose: ABI description for Nios II KGDB/GDB register layout and breakpoint emission. Important symbols are `enum regnames`, `DBG_MAX_REG_NUM`, `NUMREGBYTES`, `BREAK_INSTR_SIZE`, and `arch_kgdb_breakpoint()` emitting `trap 30`; it integrates with `kernel/kgdb.c`. Risk/study note: `NUMREGBYTES` is defined as `DBG_MAX_REG_NUM * sizeof(GDB_SIZEOF_REG)`, which evaluates via `sizeof(size_t-like constant)` rather than `GDB_SIZEOF_REG` itself, so it deserves scrutiny.

## `sources/bpf-next/arch/nios2/include/asm/linkage.h`
Purpose: assembler alignment definitions required by generic Linux linkage macros. Exposes `__ALIGN` and `__ALIGN_STR` as `.align 4`; integration is purely build/assembly support. Study note: changing this affects function/data alignment across handwritten assembly.

## `sources/bpf-next/arch/nios2/include/asm/mmu.h`
Purpose: declares `mm_context_t` as `unsigned long`. It is a minimal type glue layer for MMU context management used by `mmu_context.h` and MM code. Study note: semantics live elsewhere; this file only fixes storage width.

## `sources/bpf-next/arch/nios2/include/asm/mmu_context.h`
Purpose: arch MMU-context interface and new-`mm` initialization. Important pieces are `mmu_context_init()`, `get_pid_from_context()`, `pgd_current`, inline `init_new_context()`, `switch_mm()`, and `activate_mm()`; it depends on `linux/mm_types.h` and generic MMU hooks. Integration role: bridges scheduler/MM to Nios II ASID/TLB handling; risk: `mm->context` starts at `0` intentionally invalid, so any code assuming immediate validity would be wrong.

## `sources/bpf-next/arch/nios2/include/asm/page.h`
Purpose: core page and address-translation definitions for Nios II. Key configuration-derived constants are `PAGE_OFFSET`, `PHYS_OFFSET`, `ARCH_PFN_OFFSET`; types `pte_t/pgd_t/pgprot_t`; and helpers like `__pa`, `__va`, `page_to_virt`, `virt_to_page`; it depends on config memory-base symbols and generic memory-model helpers. Integration role: foundational VM ABI; risk/study note: virtual/physical translation assumes a simple linear kernel mapping based on config constants.

## `sources/bpf-next/arch/nios2/include/asm/pgalloc.h`
Purpose: page-table allocation/population helpers for folded Nios II page tables. Important functions are `pmd_populate_kernel()`, `pmd_populate()`, `pgd_alloc()`, and `__pte_free_tlb`; it depends on generic pgalloc and `page_address()`. Integration role: hooks generic MM allocation paths into Nios II’s pmd/pte representation.

## `sources/bpf-next/arch/nios2/include/asm/pgtable-bits.h`
Purpose: defines hardware and software PTE bit assignments. Hardware bits include `_PAGE_GLOBAL/_EXEC/_WRITE/_READ/_CACHED`; software bits include `_PAGE_PRESENT/_ACCESSED/_DIRTY` and swap-exclusive `_PAGE_SWP_EXCLUSIVE`. Integration role: shared bit contract for TLB, page-table, swap, and cache code; study note: comments say software bits read back as zero in hardware, so software must preserve semantics itself.

## `sources/bpf-next/arch/nios2/include/asm/pgtable.h`
Purpose: main Nios II page-table API and protection definitions. Important symbols include `VMALLOC_*`, `MODULES_*`, `MKP`, `PAGE_KERNEL/PAGE_SHARED/PAGE_COPY`, `PTRS_PER_*`, `PGDIR_*`, PTE state mutators, swap encoding helpers, `set_ptes()`, and `ptep_set_access_flags()`; it depends on `page.h`, cache/TLB flush APIs, and generic nopmd support. Integration role: ties Linux VM abstractions to Nios II TLBACC layout; risks: `set_ptes()` increments raw `pte_val` by `1`, so PFN layout assumptions are critical, and `pte_none()` relies on low-bit encoding details.

## `sources/bpf-next/arch/nios2/include/asm/processor.h`
Purpose: CPU/thread architecture definitions. Important items are `NIOS2_OP_NOP/BREAK`, user-space size constants, `thread_struct` with saved kernel context, `task_pt_regs()`, `KSTK_EIP/ESP`, and `start_thread()` prototype; it depends on `ptrace.h`, `registers.h`, and `page.h`. Integration role: scheduler, procfs, and exec glue for task state.

## `sources/bpf-next/arch/nios2/include/asm/ptrace.h`
Purpose: kernel-side register-frame layout for traps/syscalls/context switches. Key structures are `struct pt_regs` and `struct switch_stack`, plus helpers `user_mode()`, `instruction_pointer()`, `current_pt_regs()`, and syscall-trace prototypes; it depends on UAPI ptrace definitions. Integration role: ABI shared by assembly entry code, ptrace, signals, and task creation; risk: field order is assembly-sensitive.

## `sources/bpf-next/arch/nios2/include/asm/registers.h`
Purpose: control-register numbers, access builtins, and register-bit definitions. Important symbols are `CTL_*`, `RDCTL/WRCTL`, `STATUS_*`, `ESTATUS_*`, and `TLBMISC_*`; it depends on runtime `cpuinfo` for `TLBMISC_PID_MASK` in C mode. Integration role: common low-level contract for IRQ, trap, TLB, and MMU code; risk: mixing compile-time and runtime-derived TLB masks means early use before `setup_cpuinfo()` would be unsafe.

## `sources/bpf-next/arch/nios2/include/asm/setup.h`
Purpose: setup-time arch declarations. Exposes exception/fast-handler symbols copied into exception vectors and `pagetable_init()`, depending on generic setup infrastructure. Integration role: consumed by boot/setup assembly and MM init.

## `sources/bpf-next/arch/nios2/include/asm/shmparam.h`
Purpose: shared-memory low-boundary alignment definition. Sets `SHMLBA` to `CONFIG_NIOS2_DCACHE_SIZE`, integrating SysV SHM alignment with cache geometry. Study note: this is unusually cache-size based, so config mismatches versus hardware could matter.

## `sources/bpf-next/arch/nios2/include/asm/string.h`
Purpose: advertises arch-provided `memset`, `memcpy`, and `memmove`. It defines `__HAVE_ARCH_*` and declares the functions for kernel builds, integrating `arch/nios2/lib/*` with generic callers. Study note: correctness/performance depend on those custom implementations.

## `sources/bpf-next/arch/nios2/include/asm/swab.h`
Purpose: optional byte-swap acceleration using a Nios II custom instruction. Important config gates are `CONFIG_NIOS2_CI_SWAB_SUPPORT`, `__GNUC__`, and `CONFIG_NIOS2_CI_SWAB_NO`; exported helpers are `__arch_swab16`/`__arch_swab32`. Integration role: overrides generic swab when hardware support exists; risk: tied to toolchain builtin support and correct custom-instruction number.

## `sources/bpf-next/arch/nios2/include/asm/switch_to.h`
Purpose: low-level task-switch macro wrapper around assembly `resume`. `switch_to(prev,next,last)` moves args into `r4/r5`, calls `resume`, and returns previous task in `last`; integration is scheduler context switching. Study note: clobber list and calling convention must stay aligned with `entry.S`.

## `sources/bpf-next/arch/nios2/include/asm/syscall.h`
Purpose: arch syscall register ABI helpers for tracing/audit/seccomp. Important functions expose syscall number, rollback, error/return-value encoding, argument access, and `AUDIT_ARCH_NIOS2`; it depends on `pt_regs` layout where `r2` is nr/retval and `r7` is error flag. Integration role: generic syscall instrumentation backend; risk: Nios II’s “positive errno + separate flag” convention differs from many Linux ports.

## `sources/bpf-next/arch/nios2/include/asm/syscalls.h`
Purpose: arch syscall prototypes. Declares `sys_cacheflush()` and clone3 wrapper `__sys_clone3()`, then includes generic syscall declarations. Integration role: feeds syscall table compilation and type checking.

## `sources/bpf-next/arch/nios2/include/asm/thread_info.h`
Purpose: low-level per-thread metadata and flag bits. Important items are `THREAD_SIZE`, `struct thread_info`, `current_thread_info()`, `TIF_*` and `_TIF_*`, and `_TIF_WORK_MASK`; it is consumed heavily by entry assembly and scheduler code. Risk/study note: comment explicitly says assembly constants must be updated if `thread_info` layout changes.

## `sources/bpf-next/arch/nios2/include/asm/timex.h`
Purpose: cycle-counter type and entropy helper declarations. Exposes `cycles_t`, `get_cycles()`, and `random_get_entropy()` fallback logic; integration role is delay loops, timekeeping, and entropy harvesting. Study note: `get_cycles()` can legitimately return 0 before timer init.

## `sources/bpf-next/arch/nios2/include/asm/tlb.h`
Purpose: TLB/MMU interface header. Declares `set_mmu_pid()` and intentionally routes generic TLB gathering through `asm-generic/tlb.h`, with a note that range flushing is not optimized enough to use specially. Integration role: MMU backend glue.

## `sources/bpf-next/arch/nios2/include/asm/tlbflush.h`
Purpose: public TLB flush API declarations and page-sized inline wrappers. Important functions are `flush_tlb_all/mm/range/kernel_range`, inline `flush_tlb_page/kernel_page`, and `reload_tlb_page()`. Integration role: used by fault, pgtable, cache, and mapping code.

## `sources/bpf-next/arch/nios2/include/asm/traps.h`
Purpose: trap constants and exception handler prototypes. Defines `TRAP_ID_SYSCALL` and declares `_exception()` and `do_page_fault()`, integrating assembly trap dispatch with C handlers. Study note: trap numbers are part of the architecture ABI.

## `sources/bpf-next/arch/nios2/include/asm/uaccess.h`
Purpose: Nios II user-memory access primitives and inline asm fast paths. Important pieces are `__clear_user/clear_user`, `raw_copy_{from,to}_user` declarations, `__get_user`/`get_user`, `__put_user`/`put_user`, exception-table snippets, and support for 8-byte values via copying; it depends on `access_ok`, `extable`, and page definitions. Integration role: foundational userspace access layer for syscalls, signals, and misalignment fixups; risks: default-size fallback in `__put_user_common` is marked suspicious in-source and merits review.

## `sources/bpf-next/arch/nios2/include/asm/unistd.h`
Purpose: arch syscall feature flags layered on UAPI syscall numbers. It includes `uapi/asm/unistd.h` and sets `__ARCH_WANT_STAT64` and `__ARCH_WANT_SET_GET_RLIMIT`. Integration role: steers generic syscall header generation/selection.

## `sources/bpf-next/arch/nios2/include/asm/vmalloc.h`
Purpose: empty arch placeholder for vmalloc-related overrides. Integration role is mainly include-path completeness; no behavior is defined here. Study note: all vmalloc behavior comes from other arch/generic files.

## `sources/bpf-next/arch/nios2/include/uapi/asm/Kbuild`
Purpose: UAPI header export/build manifest. It marks `unistd_32.h` as generated syscall header and `ucontext.h` as generic-exported. Integration role: controls installed userspace headers.

## `sources/bpf-next/arch/nios2/include/uapi/asm/byteorder.h`
Purpose: declares Nios II as little-endian for userspace ABI. It simply includes `linux/byteorder/little_endian.h`, affecting UAPI structures and toolchains. Study note: endian assumption is ABI-critical.

## `sources/bpf-next/arch/nios2/include/uapi/asm/elf.h`
Purpose: Nios II ELF ABI definitions for userspace/core dumps/modules. Important content is relocation IDs `R_NIOS2_*`, `ELF_NGREG = 49`, greg/fpreg types, and `ELF_CLASS/DATA/ARCH`; it depends on `linux/ptrace.h`. Integration role: linker/module/ptrace/core ABI contract; risk: relocation numbering must match toolchain/binutils.

## `sources/bpf-next/arch/nios2/include/uapi/asm/ptrace.h`
Purpose: userspace ptrace register numbering ABI. It defines `PTR_*` indices for 49 GPR/control registers and `struct user_pt_regs { __u32 regs[49]; }`. Integration role: must stay consistent with KGDB, ELF regsets, and kernel `ptrace.c`.

## `sources/bpf-next/arch/nios2/include/uapi/asm/sigcontext.h`
Purpose: signal-context userspace ABI. Defines `MCONTEXT_VERSION` and `struct sigcontext` with `gregs[32]`; it is consumed by signal frame setup/restore. Risk/study note: versioning is explicitly checked during `rt_sigreturn`.

## `sources/bpf-next/arch/nios2/include/uapi/asm/signal.h`
Purpose: Nios II-specific userspace signal ABI tweak. It defines `SA_RESTORER` then includes generic signal definitions, enabling the fixed sigreturn trampoline path. Integration role: consumed by libc/kernel signal setup.

## `sources/bpf-next/arch/nios2/include/uapi/asm/unistd.h`
Purpose: userspace inclusion point for Nios II syscall numbers. It simply includes `asm/unistd_32.h`, integrating generated syscall numbering into UAPI.

## `sources/bpf-next/arch/nios2/kernel/Makefile`
Purpose: build manifest for Nios II kernel objects. It always builds core boot/trap/time/process files, conditionally adds `kgdb.o`, `module.o`, and `misaligned.o` based on config, and emits `vmlinux.lds`. Integration role: documents the subsystem composition and config gates.

## `sources/bpf-next/arch/nios2/kernel/asm-offsets.c`
Purpose: generates C-to-assembly structure offsets. It emits offsets for `task_struct.thread`, `thread_struct`, `pt_regs`, `switch_stack`, and `thread_info`; it depends on `linux/kbuild.h` macros. Integration role: keeps handwritten assembly in `entry.S/head.S` aligned with C layouts; risk: any struct drift requires regeneration.

## `sources/bpf-next/arch/nios2/kernel/cpuinfo.c`
Purpose: populates runtime `cpuinfo` from devicetree and exposes `/proc/cpuinfo`. Important symbols are global `struct cpuinfo cpuinfo`, `setup_cpuinfo()`, property reads like `altr,has-*`, cache/TLB fields, and `cpuinfo_op` under `CONFIG_PROC_FS`; it depends on OF APIs and config cache-size constants. Integration role: runtime hardware capability source for cache/TLB/MMU code; risks: several properties are fatal if missing/zero, and config-vs-DT mismatches only warn.

## `sources/bpf-next/arch/nios2/kernel/entry.S`
Purpose: central exception, syscall, interrupt, context-switch, and kuser-helper assembly. Key pieces are exception/trap tables, `inthandler`, syscall entry/trace paths, `ret_from_exception`, IRQ dispatch, `resume`, fork return stubs, and kuser helpers `__kuser_cmpxchg`/`__kuser_sigtramp`; it depends on generated offsets, thread flags, syscall table, and trap C helpers. Integration role: lowest-level control-transfer path for the whole port; risks/study notes: syscall error encoding is arch-specific, `kuser_cmpxchg_check` rewrites interrupted user PC, and many paths rely on exact `pt_regs/switch_stack` layout.

## `sources/bpf-next/arch/nios2/kernel/head.S`
Purpose: earliest boot code, cache init, relocation-to-RAM, exception hooks, fast TLB miss handler, `.bss` clearing, and handoff to `start_kernel`. Important symbols are `_start`, `exception_handler_hook`, `fast_handler`, `_current_thread`, and `nios2_boot_init`; it depends on linker symbols and config cache sizes. Integration role: establishes executable runtime state before C code; risks: relocation logic assumes correct VMA/LMA relationship, and fast TLB handler is extremely layout-sensitive.

## `sources/bpf-next/arch/nios2/kernel/insnemu.S`
Purpose: emulates unimplemented Nios II arithmetic instructions after instruction traps. It restores/saves full register state, decodes opcode fields, and implements software `div/divu/mul/muli/mulx*` loops before `eret`; it depends on exception-frame layout and trap routing. Integration role: allows kernels built for optional hardware instructions to run on cores lacking them; risks: comments document unsupported operand/destination corner cases (`et`, `sp`, `ea`) and emulation performance is inherently slow.

## `sources/bpf-next/arch/nios2/kernel/irq.c`
Purpose: interrupt-controller glue for CPU interrupt lines. Important pieces are `do_IRQ()`, software-shadowed `ienable`, irq-chip mask/unmask methods using `WRCTL(CTL_IENABLE)`, linear irq-domain setup in `init_IRQ()`, and OF compatible matching. Integration role: maps raw CPU interrupt bits to Linux virqs; risk: only one CPU interrupt domain is assumed.

## `sources/bpf-next/arch/nios2/kernel/kgdb.c`
Purpose: Nios II KGDB implementation. Key symbols are `dbg_reg_def[]`, `dbg_get_reg()`, `dbg_set_reg()`, `sleeping_thread_to_gdb_regs()`, `kgdb_arch_handle_exception()`, `kgdb_breakpoint_c()`, and `arch_kgdb_ops`; it depends on `pt_regs` offsets and trap 30 dispatch. Integration role: debugger register marshalling and breakpoint handling; risk: many registers are hard-coded as unavailable (`offset = -1`) and always serialize as zero.

## `sources/bpf-next/arch/nios2/kernel/misaligned.c`
Purpose: optional software fixup for misaligned loads/stores. Important symbols are emulated opcodes (`INST_LDHU/STH/LDH/STW/LDW`), `ma_usermode` policy bits, stack-register offset tables, `handle_unaligned_c()`, and `misaligned_init()`; it depends on `uaccess`, trap helpers, and precise syscall frame layout. Integration role: turns certain alignment traps into software emulation for kernel/user space; risks: only a small opcode subset is handled, and register-offset reconstruction is fragile.

## `sources/bpf-next/arch/nios2/kernel/module.c`
Purpose: applies ELF RELA relocations for loadable kernel modules and flushes caches afterward. Important logic is `apply_relocate_add()` handling `R_NIOS2_*` relocation types and `module_finalize()` calling `flush_cache_all()`. Integration role: loader backend for Nios II modules; risks: relocation overflow/range checks are manual, only a subset of relocation types is supported, and unknown types abort load.

## `sources/bpf-next/arch/nios2/kernel/nios2_ksyms.c`
Purpose: exports arch-provided symbols to modules. It exports custom memory routines, `flush_icache_range`, and several libgcc helper routines used by the compiler. Integration role: ensures modules can link against arch runtime support; study note: libgcc prototypes are intentionally loose.

## `sources/bpf-next/arch/nios2/kernel/process.c`
Purpose: arch process-management glue. Important functions are machine power/restart/halt stubs, `show_regs()`, `copy_thread()`, `dump()`, `__get_wchan()`, `start_thread()`, and `nios2_clone()`; it depends on `task_pt_regs`, `switch_stack`, and syscall ABI. Integration role: task creation, crash diagnostics, reboot, and exec setup; risks: restart/poweroff are board-minimal busy loops or direct jumps, and `copy_thread()` relies on exact stack framing.

## `sources/bpf-next/arch/nios2/kernel/prom.c`
Purpose: early devicetree selection and scanning. `early_init_devtree()` chooses DTB from a physical config address, built-in blob, or passed parameter, then calls `early_init_dt_scan()`. Integration role: boot-time hardware description source; risk: address selection is config-conditional and assumes valid headers before dereference.

## `sources/bpf-next/arch/nios2/kernel/ptrace.c`
Purpose: ptrace/regset implementation for Nios II. Important pieces are `genregs_get/set()`, `nios2_regsets`, `task_user_regset_view()`, syscall trace entry/exit hooks, and `arch_ptrace()` passthrough; it depends on `pt_regs` plus `switch_stack` for callee-saved registers. Integration role: debugger/core-dump register exposure; risk: general-regset layout must stay consistent with UAPI `PTR_*` numbering and signal/KGDB conventions.

## `sources/bpf-next/arch/nios2/kernel/setup.c`
Purpose: main arch boot/setup path after early assembly. Key pieces are `copy_exception_handler()`, `copy_fast_tlb_miss_handler()`, `nios2_boot_init()`, lowmem bound helpers, and `setup_arch()` orchestrating memblock, FDT, CPU info, MMU, exception vectors, and paging. Integration role: transitions from early boot to fully initialized arch state; risks: runtime code copying into exception vectors must flush caches correctly, and command-line/DTB precedence is config-sensitive.

## `sources/bpf-next/arch/nios2/kernel/signal.c`
Purpose: realtime signal frame build/restore and syscall-restart logic. Important symbols are `struct rt_sigframe`, `rt_restore_ucontext()`, `do_rt_sigreturn()`, `rt_setup_ucontext()`, `setup_rt_frame()`, `do_signal()`, and `do_notify_resume()`; it depends on UAPI `sigcontext`, kuser sigtramp mapping, and syscall register conventions. Integration role: user signal delivery/return path; risks: gregs indexing is hand-coded and must match UAPI, and restart handling depends on `orig_r2/orig_r7` plus `regs->r1`.

## `sources/bpf-next/arch/nios2/kernel/sys_nios2.c`
Purpose: Nios II-specific syscalls. `sys_cacheflush()` validates VMA ownership then flushes cache range; `sys_getpagesize()` returns `PAGE_SIZE`. Integration role: exposes cache maintenance to userspace and a legacy page-size syscall; risk: `sys_cacheflush()` only supports `op == 0` and single-VMA containment.

## `sources/bpf-next/arch/nios2/kernel/syscall_table.c`
Purpose: defines the syscall dispatch table. It aliases `sys_mmap2` and `sys_clone3`, pre-fills the table with `sys_ni_syscall`, then includes generated `asm/syscall_table_32.h`. Integration role: assembly syscall entry indexes into this array; risk: table shape must match `__NR_syscalls`.

## `sources/bpf-next/arch/nios2/kernel/time.c`
Purpose: timer, clockevent, clocksource, cycle counter, and persistent-clock setup using Altera timer IP. Important structures are `nios2_timer`, `nios2_clockevent_dev`, `nios2_clocksource`; key functions include snapshot reads, `get_cycles()`, clockevent methods, `nios2_clockevent_init()`, `nios2_clocksource_init()`, `nios2_time_init()`, and `time_init()`. Integration role: core timekeeping and delay calibration; risks: requires at least two timer DT instances, assumes down-counting hardware, and uses CPU-local IRQ disable around snapshot reads.

## `sources/bpf-next/arch/nios2/kernel/traps.c`
Purpose: C-side exception/trap handling and stack dumping. Important functions are `die()`, `_exception()`, `show_stack()`, `breakpoint_c()`, conditional `handle_unaligned_c()`, illegal/division/supervisor trap handlers, `unhandled_exception()`, and user trap-signal mappings. Integration role: terminal fault policy and signal conversion for trap causes; risk: kernel faults without fixup escalate to `make_task_dead()` or diagnostics rapidly.

## `sources/bpf-next/arch/nios2/kernel/vmlinux.lds.S`
Purpose: linker script for Nios II kernel image layout. Important details are start address `CONFIG_NIOS2_MEM_BASE | CONFIG_NIOS2_KERNEL_REGION_BASE`, section ordering, GOT placement, exception table alignment, init/percpu/data/BSS layout, and `ENTRY(_start)`. Integration role: boot/runtime memory map contract with `head.S`; risk: section placement assumptions feed relocation, cache, and exception-vector copying logic.

## `sources/bpf-next/arch/nios2/lib/Makefile`
Purpose: build manifest for Nios II lib routines. It builds `delay.o`, `memcpy.o`, `memmove.o`, and `memset.o`, which back `__HAVE_ARCH_*` declarations and exported symbols.

## `sources/bpf-next/arch/nios2/lib/delay.c`
Purpose: busy-wait delay implementation using `get_cycles()`. Important functions are `__delay()`, `__const_udelay()`, `__udelay()`, and `__ndelay()`, all exported; it depends on `loops_per_jiffy`, HZ, and `cpu_relax()`. Integration role: generic delay backend; risk: accuracy depends on `get_cycles()` availability and timer calibration.

## `sources/bpf-next/arch/nios2/lib/memcpy.c`
Purpose: optimized forward-only `memcpy` with aligned word-copy helpers derived from glibc. Key internals are `_wordcopy_fwd_aligned()`, `_wordcopy_fwd_dest_aligned()`, `BYTE_COPY_FWD`, `WORD_COPY_FWD`, and exported `memcpy()`/`memcpyb()`. Integration role: core memory primitive used broadly across kernel and modules; risk: no overlap handling by design, and correctness depends on alignment arithmetic and `unsigned long` word assumptions.

## `sources/bpf-next/arch/nios2/lib/memmove.c`
Purpose: overlap-safe move routine with forward/backward aligned fast paths. It depends only on basic types/string declarations and integrates as the arch `memmove`. Study note: it uses `long`/`short` stores based on alignment heuristics, so portability is tied to 32-bit Nios II assumptions.

## `sources/bpf-next/arch/nios2/lib/memset.c`
Purpose: optimized `memset` with inline assembly for alignment and word stores. Key behavior fills byte/halfword/word portions after composing a replicated-byte word; integration is the arch `memset`. Risk/study note: asm mutates counters/pointers in-place and assumes 32-bit store granularity.

## `sources/bpf-next/arch/nios2/mm/Makefile`
Purpose: build manifest for Nios II MM subsystem. It compiles cache, DMA, exception-table, fault, init, ioremap, context, pgtable, TLB, and uaccess backends, showing the port’s MM split.

## `sources/bpf-next/arch/nios2/mm/cacheflush.c`
Purpose: data/instruction cache maintenance implementation. Important functions are internal `__flush_*`/`__invalidate_dcache`, public `flush_cache_*`, `flush_icache_range`, `flush_dcache_range`, folio/page helpers, `update_mmu_cache_range()`, and user-page copy/clear routines; it depends on runtime `cpuinfo`, folio APIs, and TLB reload. Integration role: coherence layer for exec mappings, aliases, DMA-adjacent paths, and page faults; risks: several paths bound flush span by cache size, and alias handling is limited to current `active_mm`/shared mappings.

## `sources/bpf-next/arch/nios2/mm/dma-mapping.c`
Purpose: arch DMA cache maintenance and uncached-address adjustment. Important functions are `arch_sync_dma_for_device()`, `arch_sync_dma_for_cpu()`, `arch_dma_prep_coherent()`, and `arch_dma_set_uncached()`, depending on `phys_to_virt` and cacheflush APIs. Integration role: DMA API backend; risk: `arch_dma_set_uncached()` computes `addr |= CONFIG_NIOS2_IO_REGION_BASE` but returns `(void *)ptr`, which looks inconsistent and worth auditing.

## `sources/bpf-next/arch/nios2/mm/extable.c`
Purpose: exception-table fixup lookup for faulting kernel accesses. `fixup_exception()` searches exception tables using `regs->ea` and rewrites the PC on match. Integration role: shared recovery path for uaccess, faults, and misalignment/trap handlers.

## `sources/bpf-next/arch/nios2/mm/fault.c`
Purpose: page-fault handler for user, kernel, and vmalloc faults. Important logic includes cause decoding, `handle_mm_fault()` path, signal/panic handling, and vmalloc top-level page-table synchronization using `pgd_current`/`init_mm`; it depends on MMU context, page-table helpers, and trap APIs. Integration role: central virtual-memory fault resolution; risks: kernel vmalloc faults avoid locks by copying kernel page-table entries, so correctness depends on page-table shape and current `pgd_current`.

## `sources/bpf-next/arch/nios2/mm/init.c`
Purpose: memory-management initialization, swapper page tables, kuser mapping, and execmem range setup. Important items are `pgd_current`, `paging_init()`, `mmu_init()`, `swapper_pg_dir`, `invalid_pte_table`, `alloc_kuser_page()`, `arch_setup_additional_pages()`, `protection_map`, and optional `execmem_arch_setup()`. Integration role: finalizes VM environment and user-visible kuser helper mapping; risk: kuser page contents are copied from assembly text and must stay synchronized with signal/entry assumptions.

## `sources/bpf-next/arch/nios2/mm/ioremap.c`
Purpose: manual kernel virtual mapping of physical I/O regions. Key helpers are `remap_area_pte/pmd/pages()`, `ioremap()`, and `iounmap()`, using page-table allocation plus TLB/cache flushes; it special-cases low physical addresses into `CONFIG_NIOS2_IO_REGION_BASE`. Integration role: MMIO mapping backend; risks: code forbids remapping non-reserved RAM, assumes uncached low-address aliasing, and `iounmap()` has a surprising threshold check that merits careful reading.

## `sources/bpf-next/arch/nios2/mm/mmu_context.c`
Purpose: ASID/versioned MMU-context allocator and switcher. Important symbols are `PID_*`, `VERSION_*`, `FIRST_CTX`, `next_mmu_context`, `mmu_context_init()`, `get_new_context()`, `switch_mm()`, `activate_mm()`, and `get_pid_from_context()`; it depends on runtime `cpuinfo` TLB PID bits and TLB/cache flush routines. Integration role: scheduler/MMU bridge; risk: ASID wrap triggers global cache+TLB flush, so PID-bit sizing directly affects performance.

## `sources/bpf-next/arch/nios2/mm/pgtable.c`
Purpose: Nios II PGD allocation/initialization. Important functions are `pgd_init()`, `pgd_alloc()`, and `pagetable_init()`, built around `invalid_pte_table` sentinels and copying kernel half from `init_mm`. Integration role: foundational page-table construction for new address spaces; study note: both user and kernel halves are initialized to invalid tables before kernel entries are copied where needed.

## `sources/bpf-next/arch/nios2/mm/tlb.c`
Purpose: software-managed TLB operations for Nios II. Important logic includes `replace_tlb_one_pid()`, per-page flush/reload, kernel/global flushes, debug dump helpers, PID-wide flush, `flush_tlb_mm/all`, and `set_mmu_pid()`; it depends on control-register definitions, `cpuinfo` TLB geometry, and page-table bits. Integration role: actual hardware translation cache management for MM; risks: many operations assume unique `{addr,pid}` entries across ways, and invalidation uses fabricated `pteaddr_invalid()` values.

## `sources/bpf-next/arch/nios2/mm/uaccess.c`
Purpose: assembly implementations of `raw_copy_from_user` and `raw_copy_to_user`. They optimize aligned byte/halfword/word copying with exception-table recovery and export both symbols. Integration role: performance-critical base used by inline uaccess macros; risk: correctness hinges on the handwritten state machine and extable entries.

## `sources/bpf-next/arch/nios2/platform/Makefile`
Purpose: build manifest for Nios II platform support. It currently builds only `platform.o`, indicating a minimal platform layer.

## `sources/bpf-next/arch/nios2/platform/platform.c`
Purpose: late init of SoC identification and fixed-clock registration from OF. Important pieces are `clk_match[]`, `nios2_soc_device_init()`, `soc_device_attribute` allocation/registration, and `of_clk_init()`. Integration role: exposes machine/family metadata and initializes clock providers; risk: failure to register the SoC device is tolerated after cleanup.

## `sources/bpf-next/arch/openrisc/Kbuild`
Purpose: top-level OpenRISC subdirectory build manifest. It includes `lib/`, `kernel/`, and `mm/`, and marks `boot/` as a clean-only subdir. Integration role: overall architecture build composition.

## `sources/bpf-next/arch/openrisc/Kconfig`
Purpose: main OpenRISC architecture configuration. It defines `OPENRISC`, selects many generic capabilities, exposes CPU instruction-feature toggles (`FF1/FL1/MUL/DIV/CMOV/ROR/RORI/SEXT`), SMP/FPU/debug options, default DTB/cmdline settings, and MMU/endianness assumptions. Integration role: drives compiler flags, feature selection, and ABI/kernel behavior; risk: several options directly change emitted instructions, so kernel binaries become hardware-specific.

## `sources/bpf-next/arch/openrisc/Kconfig.debug`
Purpose: placeholder debug Kconfig file. It intentionally contains no options but preserves include structure for the architecture.

## `sources/bpf-next/arch/openrisc/Makefile`
Purpose: architecture-specific build flags and binary target wiring for OpenRISC. Important parts are `KBUILD_DEFCONFIG`, `OBJCOPYFLAGS`, `LIBGCC`, base `KBUILD_CFLAGS`, config-driven `-mhard/-msoft-*` and optional instruction flags, plus `vmlinux.bin` boot target generation. Integration role: translates Kconfig CPU-feature choices into compiler ISA options; risk: mismatched config vs hardware support can generate illegal instructions.

## `sources/bpf-next/arch/openrisc/boot/Makefile`
Purpose: boot-image rule for `vmlinux.bin`. It defines `OBJCOPYFLAGS_vmlinux.bin := -O binary` and an `if_changed,objcopy` rule, integrating boot artifact generation with Kbuild.

## `sources/bpf-next/arch/openrisc/boot/dts/Makefile`
Purpose: devicetree build manifest for built-in DTBs. It appends `$(CONFIG_BUILTIN_DTB_NAME).dtb` to `dtb-y`, so DTB selection is purely config-driven.

## `sources/bpf-next/arch/openrisc/include/asm/Kbuild`
Purpose: OpenRISC arch-header export/build manifest. It marks `syscall_table_32.h` as generated and several headers as generic aliases (`extable.h`, `kvm_para.h`, locks, `user.h`). Integration role: controls installed/generated asm headers.

## `sources/bpf-next/arch/openrisc/include/asm/asm-offsets.h`
Purpose: thin wrapper including generated offsets. Integration role: gives assembly access to `generated/asm-offsets.h`; behavior lives in the generated file.

## `sources/bpf-next/arch/openrisc/include/asm/atomic.h`
Purpose: LL/SC-style atomic integer operations using `l.lwa/l.swa`. It defines macro-generated `arch_atomic_{add,sub,and,or,xor}` variants, return/fetch forms, `arch_atomic_fetch_add_unless()`, and simple read/set helpers; it depends on `asm/cmpxchg.h`. Integration role: core atomic API backend; risk: all progress depends on correct retry semantics and availability of atomic load/store instructions.

## `sources/bpf-next/arch/openrisc/include/asm/barrier.h`
Purpose: OpenRISC memory barrier and nop definitions. It provides `mb()` as `l.msync`, `nop()` as `l.nop`, then includes generic barriers. Integration role: ordering primitive for atomics/locks/IO.

## `sources/bpf-next/arch/openrisc/include/asm/bitops.h`
Purpose: OpenRISC bit-operations aggregation header. It pulls in arch or generic implementations for ffs/fls/hweight/atomic bitops/locking and requires inclusion through `linux/bitops.h`. Integration role: central bitops surface for the architecture.

## `sources/bpf-next/arch/openrisc/include/asm/bitops/__ffs.h`
Purpose: arch `__ffs()` implementation when instruction `l.ff1` is available. Under `CONFIG_OPENRISC_HAVE_INST_FF1` it emits one instruction and returns `ret - 1`; otherwise it falls back to generic code. Integration role: fast find-first-set primitive; risk: depends on config accurately reflecting hardware ISA.

## `sources/bpf-next/arch/openrisc/include/asm/bitops/__fls.h`
Purpose: arch `__fls()` implementation when `l.fl1` exists. It mirrors `__ffs.h`, returning `ret - 1` or falling back generically. Integration role: fast highest-set-bit primitive.

## `sources/bpf-next/arch/openrisc/include/asm/bitops/atomic.h`
Purpose: atomic bit set/clear/change/test helpers implemented with `l.lwa/l.swa` retry loops. Important functions are `set_bit`, `clear_bit`, `change_bit`, and test-and-* variants. Integration role: lockless bitfield primitives used across kernel subsystems; risk: no explicit barriers beyond `"memory"` clobbers, so semantics rely on generic locking wrappers where needed.

## `sources/bpf-next/arch/openrisc/include/asm/bitops/ffs.h`
Purpose: user-facing `ffs()` acceleration using `l.ff1` when configured. Otherwise it falls back to generic `ffs`. Integration role: small utility primitive with ISA gating.

## `sources/bpf-next/arch/openrisc/include/asm/bitops/fls.h`
Purpose: user-facing `fls()` acceleration using `l.fl1` when configured. It integrates directly with generic callers that need highest-set-bit detection.

## `sources/bpf-next/arch/openrisc/include/asm/bug.h`
Purpose: bug/oops arch hook declarations. It includes generic bug support and declares `die(const char *, struct pt_regs *, long)`. Integration role: lets generic BUG handling call into OpenRISC-specific fatal reporting.

## `sources/bpf-next/arch/openrisc/include/asm/cache.h`
Purpose: cache-line constants and `__ro_after_init` aliasing for OpenRISC. It hardcodes `L1_CACHE_BYTES = 16` and `L1_CACHE_SHIFT = 4`. Risk/study note: the file itself notes these should ideally come from CPU data, so hardcoding is a portability/performance risk.

## `sources/bpf-next/arch/openrisc/include/asm/cacheflush.h`
Purpose: cache maintenance API declarations and generic integration. It declares local flush/invalidate helpers, SMP icache broadcast behavior, convenience block macros, `sync_icache_dcache()`, `PG_dc_clean`, and minimal `flush_dcache_folio/page` semantics before including generic cacheflush support. Integration role: contract for MM, exec, and DMA/cache coherence; study note: dirty/clean tracking is page-flag based rather than eager flushing.

## `sources/bpf-next/arch/openrisc/include/asm/cmpxchg.h`
Purpose: `cmpxchg`/`xchg` implementations for 1/2/4-byte objects. Important functions are `cmpxchg_u32`, `xchg_u32`, small-width adapters `cmpxchg_small`/`xchg_small`, size-dispatchers `__cmpxchg`/`__arch_xchg`, and public macros `arch_cmpxchg`/`arch_xchg`; it depends on endianness and bitfield math. Integration role: foundational atomic primitive backend; risk: subword ops emulate via whole-word CAS and are sensitive to alignment/endianness.

## `sources/bpf-next/arch/openrisc/include/asm/cpuinfo.h`
Purpose: runtime CPU/cache description types and declarations. Defines `struct cache_desc`, per-CPU `struct cpuinfo_or1k`, and prototypes `setup_cpuinfo()`/`cpu_cache_is_present()`. Integration role: hardware capability source for cache, timing, and platform code.

## `sources/bpf-next/arch/openrisc/include/asm/delay.h`
Purpose: delay-loop interface. It includes generic delay helpers and declares `loops_per_jiffy`, integrating OpenRISC timing calibration with generic delay code.

## `sources/bpf-next/arch/openrisc/include/asm/elf.h`
Purpose: kernel-side OpenRISC ELF ABI integration. Important items are `elf_check_arch()`, `ELF_ET_DYN_BASE`, `CORE_DUMP_USE_REGSET`, `ELF_EXEC_PAGESIZE`, `ELF_CORE_COPY_REGS`, and zero `ELF_HWCAP`; it depends on UAPI ELF defs. Integration role: exec/core-dump ABI and loader validation; study note: both `EM_OR32` and `EM_OPENRISC` are accepted.

## `sources/bpf-next/arch/openrisc/include/asm/fixmap.h`
Purpose: fixed virtual-address definitions for OpenRISC. It defines `FIXADDR_TOP`, `enum fixed_addresses` entries for earlycon/text poke, `FIXADDR_SIZE/START`, `FIXMAP_PAGE_IO`, and `__set_fixmap()` prototype. Integration role: special-purpose early/patch mappings; study note: the comment admits uncertainty about reserved top pages.

## `sources/bpf-next/arch/openrisc/include/asm/fpu.h`
Purpose: minimal FPU save/restore abstraction. Under `CONFIG_FPU`, `save_fpu()`/`restore_fpu()` move `SPR_FPCSR` into `task->thread.fpcsr`; otherwise they are no-ops. Integration role: scheduler/task-switch support for the FPU status register only.

## `sources/bpf-next/arch/openrisc/include/asm/futex.h`
Purpose: futex atomic ops using OpenRISC LL/SC instructions plus extable fixups. Important pieces are `__futex_atomic_op`, `arch_futex_atomic_op_inuser()`, and `futex_atomic_cmpxchg_inatomic()`, which depend on `access_ok`, `u32 __user *`, and specific arithmetic/logical op encodings. Integration role: futex fast path backend; risk: failure handling is entirely exception-table-driven, so asm/extable correctness is critical.

## `sources/bpf-next/arch/openrisc/include/asm/insn-def.h`
Purpose: tiny instruction-size/encoding constants for OpenRISC. It defines `OPENRISC_INSN_SIZE` and `OPENRISC_INSN_NOP`, currently used by jump-label code. Integration role: ABI/tooling reference for runtime patching.

## `sources/bpf-next/arch/openrisc/include/asm/io.h`
Purpose: OpenRISC I/O mapping definitions. It declares no port-IO support (`IO_SPACE_LIMIT = 0`, `HAVE_ARCH_PIO_SIZE`, zeroed PIO constants), defines `_PAGE_IOREMAP`, and includes generic `io.h`; it depends on `pgalloc/pgtable`. Integration role: MMIO access backend and ioremap page-protection definition.

## `sources/bpf-next/arch/openrisc/include/asm/irq.h`
Purpose: interrupt-count definitions. It sets `NR_IRQS = 32`, `NO_IRQ = -1`, and includes generic irq helpers. Integration role: core IRQ-number sizing for the architecture.

## `sources/bpf-next/arch/openrisc/include/asm/irqflags.h`
Purpose: interrupt-enable state definitions for generic irqflag code. It defines `ARCH_IRQ_DISABLED` and `ARCH_IRQ_ENABLED` in terms of `SPR_SR_IEE|SPR_SR_TEE`, then includes generic irqflags support. Integration role: maps generic local_irq helpers onto status-register bits.

## `sources/bpf-next/arch/openrisc/include/asm/jump_label.h`
Purpose: static-branch/jump-label asm templates for OpenRISC. Important symbols are `HAVE_JUMP_LABEL_BATCH`, `JUMP_LABEL_NOP_SIZE`, `JUMP_TABLE_ENTRY`, `ARCH_STATIC_BRANCH_ASM`, `arch_static_branch()`, `ARCH_STATIC_BRANCH_JUMP_ASM`, and `arch_static_branch_jump()`; it depends on `OPENRISC_INSN_SIZE`. Integration role: runtime-patchable branch infrastructure; risks: emitted sequences are two instructions wide and jump-table offsets are PC-relative, so patch tooling must match this exact layout.

## `sources/bpf-next/arch/openrisc/include/asm/linkage.h`
Purpose: assembler alignment definitions for OpenRISC. It sets `__ALIGN`/`__ALIGN_STR` to `.align 0`, affecting function/data alignment in arch assembly.

## `sources/bpf-next/arch/openrisc/include/asm/mmu.h`
Purpose: defines `mm_context_t` as `unsigned long` for OpenRISC MMU context tracking. Integration role is simple type plumbing into `mmu_context.h` and MM code.

## `sources/bpf-next/arch/openrisc/include/asm/mmu_context.h`
Purpose: OpenRISC MMU-context interface declarations. Important items are `init_new_context()`, `destroy_context()`, `switch_mm()`, `activate_mm(prev,next)`, and `current_pgd[]`; it includes generic MMU hooks/context helpers. Integration role: scheduler/MM bridge to arch page-table/TLB state.

## `sources/bpf-next/arch/openrisc/include/asm/page.h`
Purpose: core OpenRISC page/address definitions. Important symbols are `PAGE_OFFSET/KERNELBASE`, typed `pte_t/pgd_t/pgprot_t`, `__va/__pa`, `virt_to_pfn`, `virt_to_page`, and `virt_addr_valid`; it includes `asm/setup.h` because FDT code needs it. Integration role: foundational VM address model; study note: kernel virtual base is fixed at `0xc0000000`.

## `sources/bpf-next/arch/openrisc/include/asm/pgalloc.h`
Purpose: page-table allocation helpers for OpenRISC. Important pieces are `pmd_populate_kernel()`, `pmd_populate()`, `pgd_alloc()` copying the kernel half from `swapper_pg_dir`, `pte_alloc_one_kernel()` declaration, and `__pte_free_tlb`; it depends on MM and memblock state. Integration role: page-table allocation backend; study note: comment notes current behavior differs from the simpler all-zero PGD style because kernel mappings must already be present.

## `sources/bpf-next/arch/openrisc/include/asm/pgtable.h`
Purpose: main OpenRISC page-table and protection definition header. Key content includes two-level/folded page-table geometry, `VMALLOC_*`, PTE bit layout (`_PAGE_*`), standard page protections, `pte_*`/`pmd_*` helpers, physical-page conversions, swap encoding, and `update_mmu_cache_range()` stub calling `update_cache()`. Integration role: the central VM ABI for OpenRISC; risks: `_PAGE_PRESENT` reuses hardware CC bit in software, and several comments note software-vs-hardware encoding subtleties.

## `sources/bpf-next/arch/openrisc/include/asm/processor.h`
Purpose: CPU/task architecture definitions for OpenRISC. Important items are `KERNEL_SR`/`USER_SR`, `TASK_SIZE`, `TASK_UNMAPPED_BASE`, minimal `thread_struct` with `fpcsr`, `task_pt_regs()`, `INIT_SP`, `KSTK_EIP/ESP`, and prototypes `start_thread()`, `__get_wchan()`, `show_registers()`. Integration role: scheduler, exec, and debug glue.


