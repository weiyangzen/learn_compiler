## `sources/bpf-next/arch/hexagon/include/asm/page.h`
Purpose: core page and address-translation definitions for Hexagon. Key items: `HEXAGON_L1_PTE_SIZE` derives from `CONFIG_PAGE_SIZE_*`, hugepage constants are hard-coded for 4MB semantics, `pte_t`/`pgd_t`/`pgprot_t` wrappers define the arch page-table value types, and `__pa`/`__va` translate via `PAGE_OFFSET` and `PHYS_OFFSET`. Dependencies/integration: pulls in `vdso/page.h`, `linux/pfn.h`, `asm/mem-layout.h`, generic memory-model helpers, and provides `clear_page`, `copy_page`, `virt_to_page`, `virt_to_pfn`, `page_to_virt` used broadly by MM code. Risks/study: page-size selection is macro-driven with no fallback; hugepage support is explicitly incomplete; `clear_page` assumes L1 write-back caching and emits Hexagon-specific cache-zero instructions.

## `sources/bpf-next/arch/hexagon/include/asm/perf_event.h`
Purpose: placeholder arch perf header. Key items: only include guards. Integration: satisfies include paths for generic perf code. Risks/study: no Hexagon-specific perf event ABI or helpers are defined here, so architecture support is likely elsewhere or minimal.

## `sources/bpf-next/arch/hexagon/include/asm/pgalloc.h`
Purpose: page-table allocation/population hooks. Key items: `pgd_alloc()` clones `swapper_pg_dir`, stamps `mm->context.generation`, and stores physical `ptbase`; `pmd_populate()` and `pmd_populate_kernel()` encode second-level table pointers with `HEXAGON_L1_PTE_SIZE`; `__pte_free_tlb` delegates to generic page-table descriptor freeing. Dependencies/integration: relies on `__pgd_alloc`, `swapper_pg_dir`, `kmap_generation`, `current->active_mm`, `max_kernel_seg`, and Hexagon MMU encoding from `page.h`. Risks/study: kernel PMD population mutates generation state under `kmap_gen_lock` and mirrors the active MM explicitly, so correctness depends on switch-time synchronization.

## `sources/bpf-next/arch/hexagon/include/asm/pgtable.h`
Purpose: main Hexagon PTE/PGD layout and manipulation API. Key items: maps VM MMU bits into `_PAGE_*`, fixes `PGDIR_SHIFT=22`, computes `PTRS_PER_PTE` from configured page size, defines protection constants (`PAGE_NONE`, `PAGE_SHARED`, `PAGE_KERNEL`), PTE/PMD clear/present helpers, swap encoding/decoding, and `set_pte()` with executable-user icache syncing. Dependencies/integration: builds on `asm/page.h`, `asm/vm_mmu.h`, generic no-PMD tables, `sync_icache_dcache()`, and Linux swap/TLB/MM layers. Risks/study: comments note incomplete hugetlb support; swap encoding steals low bits and assumes no permission bits in swap entries; `pte_modify()` masks with `PAGE_MASK`, so protection bits must stay outside physical address bits.

## `sources/bpf-next/arch/hexagon/include/asm/processor.h`
Purpose: process/thread-architecture definitions. Key items: `thread_struct` only stores `switch_sp`, `cpu_relax()` maps to `__vmyield()`, `TASK_UNMAPPED_BASE` biases mmap placement, `task_pt_regs()` locates the trap frame, and `hexagon_switch_stack` defines callee-saved context layout for assembly switching. Dependencies/integration: tied to `mem-layout.h`, `registers.h`, `hexagon_vm.h`, and `asm-offsets.c`/`vm_switch.S`. Risks/study: the switch-stack ABI is tightly coupled to assembly offsets; comments note ABI evolution from older to newer compiler conventions.

## `sources/bpf-next/arch/hexagon/include/asm/ptrace.h`
Purpose: kernel ptrace-facing helpers. Key items: declares `regs_query_register_offset/name`, defines `current_pt_regs()` from `current_thread_info() + THREAD_SIZE`, and enables single-step when `CONFIG_HEXAGON_ARCH_VERSION >= 4`. Dependencies/integration: wraps `uapi/asm/ptrace.h` and feeds tracing/kprobes/kgdb. Risks/study: single-step availability is compile-time arch-version gated.

## `sources/bpf-next/arch/hexagon/include/asm/setup.h`
Purpose: boot/setup declarations. Key items: exports `external_cmdline_buffer` and `setup_arch_memory()`. Dependencies/integration: included by setup and MM init paths, plus `uapi/asm/setup.h`. Risks/study: `external_cmdline_buffer` is declared as a single `char`, but used as a buffer symbol address from assembly; that’s intentional linker-style usage, not a scalar variable.

## `sources/bpf-next/arch/hexagon/include/asm/signal.h`
Purpose: signal delivery declarations. Key items: exports `__rt_sigtramp_template` and `do_signal()`, then imports generic signal definitions. Dependencies/integration: used by signal setup/return code and vDSO trampoline installation. Risks/study: trampoline template size is assumed to be two words.

## `sources/bpf-next/arch/hexagon/include/asm/smp.h`
Purpose: SMP interface and IPI definitions. Key items: `raw_smp_processor_id()` reads `current_thread_info()->cpu`; `enum ipi_message_type` defines reschedule/call-function/stop/timer messages; externs declare send/start/unmask helpers. Dependencies/integration: paired with `kernel/smp.c` and timer code. Risks/study: message numbering is ABI-like between callers and `__handle_ipi()`.

## `sources/bpf-next/arch/hexagon/include/asm/spinlock.h`
Purpose: arch spinlock and rwlock primitives in inline assembly. Key items: `arch_read_lock/unlock/trylock`, `arch_write_lock/unlock/trylock`, and `arch_spin_lock/unlock/trylock` use `memw_locked` with predicate retry loops; unlocks use `smp_mb()` then store zero. Dependencies/integration: requires `irqflags`, barriers, and lock types from `spinlock_types.h`; used by generic locking when inline arch ops are selected. Risks/study: all correctness depends on Hexagon LL/SC semantics; there is little fairness/backoff and comments admit SMP barrier review is needed.

## `sources/bpf-next/arch/hexagon/include/asm/spinlock_types.h`
Purpose: raw lock storage types. Key items: both `arch_spinlock_t` and `arch_rwlock_t` are a single volatile `unsigned int lock`; unlocked initializers are zero. Dependencies/integration: consumed by Linux raw spinlock infrastructure. Risks/study: simple encoding means readers increment positive counts and writers store `-1`, matching `spinlock.h`.

## `sources/bpf-next/arch/hexagon/include/asm/string.h`
Purpose: arch string/memory primitive declarations. Key items: advertises `__HAVE_ARCH_MEMCPY` and `__HAVE_ARCH_MEMSET`, declaring assembly `memcpy` and `memset` for kernel builds. Dependencies/integration: implemented in `arch/hexagon/lib`. Risks/study: no memmove; memset comment notes a future optimization path.

## `sources/bpf-next/arch/hexagon/include/asm/suspend.h`
Purpose: minimal suspend preparation hook. Key items: `arch_prepare_suspend()` always returns 0. Integration: lets generic PM code compile. Risks/study: no hardware-specific suspend validation is done.

## `sources/bpf-next/arch/hexagon/include/asm/switch_to.h`
Purpose: context-switch API declaration. Key items: declares `__switch_to(prev,next,last)` and wraps it with `switch_to(p,n,r)`. Dependencies/integration: implemented in `kernel/vm_switch.S`, used by scheduler core. Risks/study: wrapper preserves Linux’s expected `switch_to` calling convention.

## `sources/bpf-next/arch/hexagon/include/asm/syscall.h`
Purpose: syscall register ABI helpers. Key items: syscall number is in `regs->r06`; argument getters/setters memcpy six words from `r00..r05`; return/error helpers interpret `r00`; `syscall_fn` is a six-argument function-pointer type; `sys_call_table` is extern. Dependencies/integration: used by ptrace, tracing, seccomp/audit, and trap handling. Risks/study: register numbering is hard-wired; helpers assume a contiguous `pt_regs` register layout.

## `sources/bpf-next/arch/hexagon/include/asm/syscalls.h`
Purpose: arch-specific syscall prototypes not covered generically. Key items: declares `sys_hexagon_fadvise64_64`. Dependencies/integration: paired with the implementation in `syscalltab.c`. Risks/study: argument naming reflects split 64-bit ABI packing.

## `sources/bpf-next/arch/hexagon/include/asm/thread_info.h`
Purpose: low-level per-thread state at the base of the kernel stack. Key items: `THREAD_SHIFT=12`, `thread_info` stores `task`, `flags`, `cpu`, `preempt_count`, `regs`, `sp`; `INIT_THREAD_INFO` initializes bootstrap state; `current_thread_info()` uses a dedicated register; TIF bit definitions drive return-to-user work. Dependencies/integration: consumed by trap entry, scheduler, signal, and SMP code; assembly offsets are generated from this layout. Risks/study: current-thread access is ABI-sensitive because the register name comes from `THREADINFO_REG`; flags layout is part of assembly fast paths.

## `sources/bpf-next/arch/hexagon/include/asm/time.h`
Purpose: exported timing-frequency variables and timer hooks. Key items: `pcycle_freq_mhz`, `thread_freq_mhz`, `sleep_clk_freq`, `setup_percpu_clockdev()`, `ipi_timer()`. Dependencies/integration: used by setup, delay calibration, clocksource, and SMP timer broadcast code. Risks/study: units are MHz for the first two and raw sleep-clock frequency for the third.

## `sources/bpf-next/arch/hexagon/include/asm/timex.h`
Purpose: low-level timekeeping hooks. Key items: sets `CLOCK_TICK_RATE` to 19200, enables `ARCH_HAS_READ_CURRENT_TIMER`, and defines `read_current_timer()` via `__vmgettime()`. Dependencies/integration: generic timekeeping reads this timer. Risks/study: comment says TCX0-based constant is legacy and slated for removal upstream.

## `sources/bpf-next/arch/hexagon/include/asm/tlb.h`
Purpose: thin wrapper around generic TLB gather support. Dependencies/integration: includes `pagemap.h`, `tlbflush.h`, and `asm-generic/tlb.h`. Risks/study: actual invalidation behavior lives in `vm_tlb.c`/`tlbflush.h`.

## `sources/bpf-next/arch/hexagon/include/asm/tlbflush.h`
Purpose: declares TLB flush API. Key items: extern flush routines for global/mm/page/range/kernel-range/one, plus `flush_tlb_pgtables(mm,start,end)` as a no-op. Dependencies/integration: implementations are in `vm_tlb.c` or SMP-specific code. Risks/study: comments explain the no-op assumption depends on VM page-table handling by address-space structures rather than stale mappings.

## `sources/bpf-next/arch/hexagon/include/asm/traps.h`
Purpose: trap/oops declarations. Key items: `die()` and `die_if_kernel()` prototypes. Dependencies/integration: used by fault/trap code. Risks/study: none in-header.

## `sources/bpf-next/arch/hexagon/include/asm/uaccess.h`
Purpose: user-memory access declarations. Key items: declares `raw_copy_from_user`, `raw_copy_to_user`, advertises inline-copy capability macros, defines `__clear_user` to `__clear_user_hexagon`, then includes generic uaccess helpers. Dependencies/integration: implementations are in `mm/copy_*` and `mm/uaccess.c`. Risks/study: correctness depends on exception-table fixups in the assembly copy routines.

## `sources/bpf-next/arch/hexagon/include/asm/unistd.h`
Purpose: arch syscall-selection knobs. Key items: enables legacy wants (`STAT64`, `CLONE`, `VFORK`, `FORK`), marks `sys_clone3` broken, then includes `uapi/asm/unistd.h`. Dependencies/integration: shapes generic syscall exposure. Risks/study: `__ARCH_BROKEN_SYS_CLONE3` signals partial ABI lag.

## `sources/bpf-next/arch/hexagon/include/asm/vdso.h`
Purpose: Hexagon vDSO data layout. Key items: `struct hexagon_vdso` currently only contains `rt_signal_trampoline[2]`. Dependencies/integration: used by `kernel/vdso.c` and signal setup. Risks/study: very small ABI surface; signal code assumes the trampoline pointer is valid in `mm->context.vdso`.

## `sources/bpf-next/arch/hexagon/include/asm/vermagic.h`
Purpose: module vermagic arch string. Key items: `MODULE_ARCH_VERMAGIC` stringifies `PROCESSOR_MODEL_NAME`. Dependencies/integration: module loader version matching. Risks/study: correctness depends on `PROCESSOR_MODEL_NAME` being set elsewhere.

## `sources/bpf-next/arch/hexagon/include/asm/vm_fault.h`
Purpose: fault-handler entry-point declarations. Key items: read/write/execute protection fault handlers taking `pt_regs *`. Dependencies/integration: called from trap decode. Risks/study: none in-header.

## `sources/bpf-next/arch/hexagon/include/asm/vm_mmu.h`
Purpose: raw Hexagon VM MMU encoding constants. Key items: PDE size field values, L2 pointer masks by page size, PTE bits (`T/U/C/R/W/X`), cache encodings, physical-page masks for each page size, and `BIG_KERNEL_PAGE_SHIFT/SIZE`. Dependencies/integration: foundational to page-table setup, boot segment tables, and PTE macros. Risks/study: comments distinguish virtual-machine-level PTEs from real hardware; several consumers assume these bit layouts exactly.

## `sources/bpf-next/arch/hexagon/include/asm/vmalloc.h`
Purpose: placeholder vmalloc arch header. Integration: keeps include paths satisfied. Risks/study: no Hexagon-specific vmalloc tuning or constants.

## `sources/bpf-next/arch/hexagon/include/uapi/asm/Kbuild`
Purpose: UAPI export list. Key items: exports `unistd_32.h` as syscall header and marks `ucontext.h` generic. Integration: drives generated userspace header installation. Risks/study: userspace ABI depends on these mappings.

## `sources/bpf-next/arch/hexagon/include/uapi/asm/byteorder.h`
Purpose: userspace/kernel byte-order definition. Key items: exposes `__BYTEORDER_HAS_U64__` for GCC/non-strict or kernel builds and includes little-endian byteorder. Integration: shared endian ABI. Risks/study: architecture is fixed little-endian here.

## `sources/bpf-next/arch/hexagon/include/uapi/asm/param.h`
Purpose: UAPI process parameter constants. Key items: sets `EXEC_PAGESIZE` to 16384 and then includes generic params. Integration: userspace ABI for execution-page assumptions. Risks/study: this constant is fixed even though kernel page size is configurable elsewhere, so it is worth checking whether Hexagon user ABI intentionally standardizes on 16KB.

## `sources/bpf-next/arch/hexagon/include/uapi/asm/ptrace.h`
Purpose: UAPI ptrace register-access macros. Key items: `instruction_pointer()`, `user_stack_pointer()`, and `profile_pc()` map into `pt_regs`. Dependencies/integration: shared by ptrace, profiling, and debug tooling. Risks/study: `r29` is the user stack pointer by ABI.

## `sources/bpf-next/arch/hexagon/include/uapi/asm/registers.h`
Purpose: userspace-visible trap-frame and event-record layout. Key items: `struct hvm_event_record`, large `struct pt_regs` with packed paired-register unions, and access macros for ELR, cause, mode bits, PSP, BADVA, and single-step flags. Dependencies/integration: central ABI shared by entry assembly, signal/ptrace/kgdb, and core dumps. Risks/study: comments explicitly warn that register ordering must not change because `ptrace.c` and signal restoration depend on exact memory layout.

## `sources/bpf-next/arch/hexagon/include/uapi/asm/setup.h`
Purpose: userspace setup header alias. Key items: only includes `asm-generic/setup.h`. Integration: no custom UAPI setup content. Risks/study: none.

## `sources/bpf-next/arch/hexagon/include/uapi/asm/sigcontext.h`
Purpose: userspace signal context layout. Key items: `struct sigcontext` contains `user_regs_struct` and is 8-byte aligned. Dependencies/integration: used by signal frame construction and libc unwinding. Risks/study: comments require append-only extension discipline.

## `sources/bpf-next/arch/hexagon/include/uapi/asm/swab.h`
Purpose: byte-swap capability marker. Key items: `__SWAB_64_THRU_32__`. Integration: generic swab helpers can build 64-bit swaps from 32-bit ops. Risks/study: minimal.

## `sources/bpf-next/arch/hexagon/include/uapi/asm/unistd.h`
Purpose: syscall number exposure for userspace and kernel table generation. Key items: includes `asm/unistd_32.h`, renames `sync_file_range2` to syscall number 84, and undefines plain `__NR_sync_file_range`. Integration: used in three modes per comment: define numbers, declare prototypes, build syscall table. Risks/study: the override means Hexagon’s ABI differs from generic expectations for that syscall name.

## `sources/bpf-next/arch/hexagon/include/uapi/asm/user.h`
Purpose: ELF core-dump register layout for userspace tools. Key items: `struct user_regs_struct` lists GPRs, loop/address registers, mod registers, predicate bits, GP/UGP, PC/cause/badva, optional `cs0/cs1`, and padding to 48 words. Dependencies/integration: consumed by ptrace regset copyout and signal context. Risks/study: ordering intentionally differs from kernel `pt_regs`, so conversion code must remain exact.

## `sources/bpf-next/arch/hexagon/kernel/Makefile`
Purpose: Hexagon kernel object composition. Key items: always builds `vmlinux.lds`, common core objects, VM support objects, and conditional SMP/KGDB/module/DMA/stacktrace pieces. Integration: defines the architecture kernel build graph. Risks/study: VM-specific objects are mandatory, reinforcing that this port targets the Hexagon VM model.

## `sources/bpf-next/arch/hexagon/kernel/asm-offsets.c`
Purpose: generates C-to-assembly offset constants. Key items: emits offsets for `pt_regs`, `thread_info`, `hexagon_switch_stack`, `task_struct`, and `thread_struct`; also emits sizes and page/thread constants. Dependencies/integration: consumed by `vm_entry.S`, `vm_switch.S`, linker script, and other assembly. Risks/study: any struct layout change here is assembly ABI-sensitive.

## `sources/bpf-next/arch/hexagon/kernel/dma.c`
Purpose: DMA cache maintenance and coherent-pool init. Key items: `arch_sync_dma_for_device()` maps a physical address to virtual and cleans/invalidates/flushed dcache by direction; `hexagon_dma_init()` initializes the global coherent pool at `PFN_PHYS(max_low_pfn)`. Dependencies/integration: relies on cache routines from `mm/cache.c`, `phys_to_virt`, and `hexagon_coherent_pool_size` from MM init. Risks/study: assumes coherent pool space was carved out earlier by backing off `max_low_pfn`.

## `sources/bpf-next/arch/hexagon/kernel/head.S`
Purpose: early boot entry and initial page-table handoff to the VM. Key items: computes physical `swapper_pg_dir`, patches identity and kernel `PAGE_OFFSET` mappings in 4MB chunks, calls `__vmnewmap`, jumps into virtual space, tears down VA=PA aliases, installs provisional vectors, sets up the init task stack and `THREADINFO_REG`, zeros `.bss`, optionally stores `__phys_offset`, and calls `start_kernel`; also reserves `external_cmdline_buffer` as one page. Dependencies/integration: depends on VM trap wrappers, segment-table symbols, thread-info layout, and linker symbols like `_end`/`__bss_start`. Risks/study: boot correctness is tightly coupled to MMU bit constants and VM behavior; comments mark several fragile assumptions.

## `sources/bpf-next/arch/hexagon/kernel/hexagon_ksyms.c`
Purpose: exports Hexagon-specific assembly/lib symbols to modules. Key items: exports uaccess helpers, VM trap wrappers, `memcpy`, `memset`, `__phys_offset`, `_dflt_cache_att`, aligned memcpy helper, software divide/mod helpers, and `csum_tcpudp_magic`. Dependencies/integration: module code can link against these non-generic arch routines. Risks/study: exported arithmetic helpers indicate toolchain-generated calls are expected in modules.

## `sources/bpf-next/arch/hexagon/kernel/irq_cpu.c`
Purpose: first-level interrupt-controller glue on top of VM interrupt operations. Key items: `mask_irq`, `unmask_irq`, `eoi_irq`, dummy `set_wake`, `hexagon_irq_chip`, and `init_IRQ()` registering `handle_fasteoi_irq` for `HEXAGON_CPUINTS`. Dependencies/integration: uses VM interrupt ops like `__vmintop_locdis/locen/globen`; platform-specific second-level controllers are expected to cascade into these IRQs. Risks/study: wake support is knowingly bogus to satisfy a serial driver workaround.

## `sources/bpf-next/arch/hexagon/kernel/kgdb.c`
Purpose: KGDB register mapping and trap notifier integration. Key items: `dbg_reg_def[]` maps GDB register names to `pt_regs` offsets, `arch_kgdb_ops.gdb_bpt_instr` encodes `trap0(#0xDB)`, get/set helpers copy register values, and notifier-based exception entry hooks into `notify_die`. Dependencies/integration: tied directly to `pt_regs`, trap handling, and `task_pt_regs()`. Risks/study: comments say parts are “not yet working”; sleeping-thread register export is intentionally incomplete.

## `sources/bpf-next/arch/hexagon/kernel/module.c`
Purpose: Hexagon ELF module relocation support. Key items: `module_frob_arch_sections()` warns about `.plt/.got.plt/.rela.plt`; `apply_relocate_add()` handles `R_HEXAGON_B22_PCREL`, `HI16`, `LO16`, `32`, and `32_PCREL`, rejecting GOT/PLT and unknown relocation types. Dependencies/integration: part of the kernel module loader. Risks/study: branch relocation range is validated; modules built with shared-library style PLT/GOT are effectively unsupported.

## `sources/bpf-next/arch/hexagon/kernel/process.c`
Purpose: thread startup, fork frame setup, idle, wait-channel, and return-to-user work processing. Key items: `start_thread()` zeroes regs and sets usermode PC/SP, `arch_cpu_idle()` calls `__vmwait`, `copy_thread()` builds a child `pt_regs` and `hexagon_switch_stack`, `__get_wchan()` walks saved frame pointers, and `do_work_pending()` handles resched/signals/resume work. Dependencies/integration: tightly connected to `vm_entry.S` return paths, `thread_info`, `do_signal()`, and scheduler hooks. Risks/study: kernel-thread fork path uses `args->fn` via saved `r24/r25`; stack layout must stay aligned with assembly `ret_from_fork`.

## `sources/bpf-next/arch/hexagon/kernel/ptrace.c`
Purpose: ptrace/regset implementation. Key items: optional single-step toggles, `genregs_get()` and `genregs_set()` map between `pt_regs` and `user_regs_struct` order, `hexagon_user_view` exposes one `PRSTATUS` regset, `ptrace_disable()` clears single-step, and `arch_ptrace()` delegates to generic request handling. Dependencies/integration: uses `membuf`, regset helpers, `task_pt_regs`, and `pt_*` accessors. Risks/study: writeback intentionally ignores `cause`/`badva`; `vmpsp` is manually synchronized from `r29` after regset writes.

## `sources/bpf-next/arch/hexagon/kernel/reset.c`
Purpose: machine restart/poweroff hooks. Key items: `machine_power_off()` stops other CPUs and calls `__vmstop`; `machine_halt()` and `machine_restart()` are empty; `pm_power_off` exported as NULL. Dependencies/integration: reboot subsystem hooks. Risks/study: restart/halt are stubs, so only poweroff has behavior here.

## `sources/bpf-next/arch/hexagon/kernel/setup.c`
Purpose: top-level architecture boot setup and `/proc/cpuinfo` support. Key items: sets fixed frequency defaults, installs VM event vector, detects simulator by probing memory after `_end`, copies external or built-in cmdline, parses early params, calls `setup_arch_memory()`, and optionally starts CPUs; `cpuinfo_op` prints a simple per-CPU model/BogoMips view. Dependencies/integration: uses `external_cmdline_buffer`, VM wrappers, time globals, mem init, and SMP start. Risks/study: early platform description is hard-wired rather than DT/firmware-derived.

## `sources/bpf-next/arch/hexagon/kernel/signal.c`
Purpose: signal frame setup, delivery, restart, and `rt_sigreturn`. Key items: `rt_sigframe` carries trampoline words, `siginfo`, and `ucontext`; `setup_sigcontext()`/`restore_sigcontext()` translate register state; `setup_rt_frame()` writes unwind magic, saves context/mask/altstack, and redirects ELR/LR/PSP to handler + vDSO trampoline; `do_signal()` handles restartable syscalls and delivery. Dependencies/integration: depends on `struct hexagon_vdso`, `sigcontext`, `pt_regs`, uaccess helpers, and generic signal core. Risks/study: restore code does not reload every saved field shown in setup; comments say only `rt_frame` flavor is used.

## `sources/bpf-next/arch/hexagon/kernel/smp.c`
Purpose: SMP bring-up and IPI handling for VM-backed CPUs. Key items: per-CPU `ipi_data.bits`, `handle_ipi()` loop over bit messages, `send_ipi()` posts VM interrupts starting at `BASE_IPI_IRQ`, `start_secondary()` reconstructs `THREADINFO_REG`, requests the local IPI IRQ, registers a dummy clockevent, and enters `cpu_startup_entry`, while `__cpu_up()` uses `__vmstart`. Dependencies/integration: tied to timer broadcast, scheduler IPIs, `init_mm`, IRQ core, and VM interrupt API. Risks/study: assumes shared MMU/TLB semantics across virtual processors; busy-waits on `cpu_online()`.

## `sources/bpf-next/arch/hexagon/kernel/stacktrace.c`
Purpose: simple frame-pointer-based stack trace capture. Key items: `save_stack_trace()` walks `struct stackframe { fp, rets; }` within current task stack bounds, honoring `trace->skip`. Dependencies/integration: used by stacktrace consumers when enabled. Risks/study: requires reliable frame pointers and only traces current task.

## `sources/bpf-next/arch/hexagon/kernel/syscalltab.c`
Purpose: syscall table definition plus one arch-specific wrapper syscall. Key items: aliases `sys_mmap2` to `sys_mmap_pgoff`, defines `SYSCALL_DEFINE6(hexagon_fadvise64_64)` calling `ksys_fadvise64_64`, aliases `sys_sync_file_range` to `sys_sync_file_range2`, and populates `sys_call_table` from `asm/syscall_table_32.h`. Dependencies/integration: consumed by `do_trap0()`. Risks/study: the table is an array of `void *`, matching the custom `syscall_fn` dispatch cast.

## `sources/bpf-next/arch/hexagon/kernel/time.c`
Purpose: clocksource/clockevent setup, delay loops, and SMP timer broadcast. Key items: VM cycle counter as clocksource, mapped RTOS timer device as oneshot clockevent, per-CPU dummy clockevents for SMP broadcast/IPI handling, deferred `time_init_deferred()` after `ioremap`, and busy-wait `__delay/__udelay` via `__vmgettime()`. Dependencies/integration: setup code seeds frequency globals; SMP code invokes `ipi_timer()`. Risks/study: timer resources are hard-coded; `fudgefactor` in `__udelay()` is heuristic simulator tuning.

## `sources/bpf-next/arch/hexagon/kernel/trampoline.S`
Purpose: assembled signal-return trampoline template. Key items: `__rt_sigtramp_template` loads `__NR_rt_sigreturn` into `r6` and executes `trap0(#1)`. Dependencies/integration: copied into the vDSO page and referenced by signal handling/unwinders. Risks/study: only RT signal return exists; plain `sigreturn` is intentionally absent.

## `sources/bpf-next/arch/hexagon/kernel/traps.c`
Purpose: main trap/exception/syscall dispatch and oops handling. Key items: maps VM causes to names, implements `show_stack`/`die`/`die_if_kernel`, fault-type helpers for misalignment/illegal/bus/cache errors, `do_genex()` cause dispatch, `do_trap0()` syscall and debug-trap handling, `do_machcheck()` stop, and `do_debug_exception()` rewriting the cause to `TRAP_DEBUG`. Dependencies/integration: central hub for `vm_entry.S`, syscall table, ptrace, KGDB, and fault handlers. Risks/study: syscall dispatch re-enables interrupts explicitly; unknown causes panic; debug-user and debug-kernel paths diverge sharply.

## `sources/bpf-next/arch/hexagon/kernel/vdso.c`
Purpose: create and map a one-page vDSO containing the signal trampoline. Key items: `vdso_init()` allocates a page, zeroes it, copies two trampoline words from `__rt_sigtramp_template`, and unmaps temporary kernel mapping; `arch_setup_additional_pages()` installs it as a special mapping and saves its base in `mm->context.vdso`; `arch_vma_name()` identifies the VMA. Dependencies/integration: used by signal delivery. Risks/study: only one vDSO feature exists; mapping is `VM_MAYWRITE` solely to support debugger COW breakpoints.

## `sources/bpf-next/arch/hexagon/kernel/vm_entry.S`
Purpose: event entry/exit path between the Hexagon VM and Linux C handlers. Key items: `save_pt_regs()`/`restore_pt_regs()` macros differ for pre-v4 vs v4+ arch state, `vm_event_entry(CHandler)` constructs a full `pt_regs`, updates `thread_info->regs`, dispatches to C, checks `do_work_pending()` for user returns, restores guest registers, and executes `VMRTE`; entry points are `_K_enter_genex/_interrupt/_trap0/_machcheck/_debug`; `ret_from_fork` also lives here. Dependencies/integration: this is the core ABI glue for traps, IRQs, scheduling, and signal return. Risks/study: extremely layout-sensitive; comments repeatedly note VM spec version differences and register assumptions.

## `sources/bpf-next/arch/hexagon/kernel/vm_events.c`
Purpose: register dump and IRQ top-half entry. Key items: `show_regs()` prints the full `pt_regs` including cause/mode and `arch_do_IRQ()` wraps `generic_handle_irq()` with `irq_enter/exit` and `set_irq_regs()`. Dependencies/integration: called from trap/oops code and VM interrupt vector entry. Risks/study: register printing assumes `cs0/cs1` exist in the struct even if hardware version gates them elsewhere.

## `sources/bpf-next/arch/hexagon/kernel/vm_init_segtable.S`
Purpose: statically linked initial segment/page tables for early boot. Key items: macros for 16MB big-kernel pages and device mappings, `swapper_pg_dir` preinitialized mostly invalid, optional early UART window, `_K_init_segtable` mapping the kernel virtual region starting at `0xC0000000` to physical memory in 4MB increments, and `_K_io_map` placeholder slots. Dependencies/integration: consumed by `head.S` and later copied into new PGDs. Risks/study: table contents are highly address-plan-specific; comments and disabled code show early-device mappings are intentionally sparse.

## `sources/bpf-next/arch/hexagon/kernel/vm_ops.S`
Purpose: callable wrappers around Hexagon VM trap instructions. Key items: entry points like `__vmrte`, `__vmsetvec`, `__vmsetie`, `__vmgettime`, `__vmwait`, `__vmstart`, `__vmstop`, `__vmclrmap`, and `__vmnewmap` mostly just issue `trap1` and return. Dependencies/integration: used throughout boot, scheduling, time, IRQ, and MM code. Risks/study: wrappers preserve a simple C ABI, but semantics are entirely delegated to the VM.

## `sources/bpf-next/arch/hexagon/kernel/vm_switch.S`
Purpose: low-level context switch. Key items: `__switch_to` saves callee-saved registers into the outgoing task’s stack frame, stores `THREADINFO_REG` and `switch_sp` into `task_struct`, loads the incoming `switch_sp`, restores callee-saved registers and `THREADINFO_REG`, then returns through restored LR. Dependencies/integration: layout depends on offsets from `asm-offsets.c` and `hexagon_switch_stack`. Risks/study: this is the other half of `copy_thread()`/`ret_from_fork`; register-save set assumes ABI/compiler conventions documented in comments.

## `sources/bpf-next/arch/hexagon/kernel/vm_vectors.S`
Purpose: VM event vector tables. Key items: `_K_provisional_vec` mostly loops except one `VMRTE` slot, and `_K_VM_event_vector` dispatches reset/machcheck/genex/debug/trap0/interrupt events to the assembly entry stubs. Dependencies/integration: installed by `head.S` then `setup.c`. Risks/study: reserved vector slots intentionally loop forever.

## `sources/bpf-next/arch/hexagon/kernel/vmlinux.lds.S`
Purpose: Hexagon linker script. Key items: starts linking at `PAGE_OFFSET`, places init text/percpu first, then aligned `.text`, init data, RW/RO data, exception table, BSS, debug sections, module info, ELF details, and `.hexagon.attributes`; uses generated `_PAGE_SIZE` and `_THREAD_SIZE`. Dependencies/integration: coupled with the early boot assumptions in `head.S` and assembly offsets generation. Risks/study: section ordering around `PAGE_OFFSET` is critical because early mappings assume where the kernel lands.

## `sources/bpf-next/arch/hexagon/lib/Makefile`
Purpose: selects Hexagon-specific lib routines. Key items: checksum, memcpy/memset, aligned memcpy helper, and software divide/mod objects. Integration: these back exported symbols and compiler runtime needs. Risks/study: absence of memmove reinforces that only selected libc-like primitives are replaced.

## `sources/bpf-next/arch/hexagon/lib/checksum.c`
Purpose: optimized checksum helpers using Hexagon intrinsics. Key items: vector-mask macros, `from64to16()` folding helper, `csum_tcpudp_magic`, `csum_tcpudp_nofold`, and `do_csum()` with alignment-aware 16-byte chunk processing. Dependencies/integration: networking stack checksum paths and exported module symbol. Risks/study: heavy use of Hexagon intrinsics and careful overread avoidance; correctness depends on bit-lane packing macros.

## `sources/bpf-next/arch/hexagon/lib/divsi3.S`
Purpose: signed 32-bit software division helper. Key items: `__hexagon_divsi3` computes sign, absolute values, shift counts, then uses subtract/shift loops and restores sign at the end. Dependencies/integration: exported for compiler-generated runtime calls. Risks/study: no explicit divide-by-zero handling is visible here; behavior depends on caller expectations/toolchain lowering.

## `sources/bpf-next/arch/hexagon/lib/memcpy.S`
Purpose: full optimized assembly `memcpy` for arbitrary alignment and size. Key items: multiple fast paths for tiny copies, aligned 8-byte copies, prolog/kernel/epilog loops with `valignb`, prefetch (`dcfetch`), zero-reserve (`dczeroa`), and careful comments explaining evolution and bug fixes. Dependencies/integration: declared in `asm/string.h`, exported to modules, and used widely. Risks/study: highly tuned and complex; comments document prior overread/underwrite bugs, so boundary handling is the main study area.

## `sources/bpf-next/arch/hexagon/lib/memcpy_likely_aligned.S`
Purpose: specialized small/medium aligned memcpy fast path. Key items: `__hexagon_memcpy_likely_aligned_min32bytes_mult8bytes` handles aligned source/destination and sizes up to 64 bytes with straight `memd` loads/stores, otherwise jumps to generic `memcpy`. Dependencies/integration: exported in `hexagon_ksyms.c`. Risks/study: preconditions are encoded by runtime checks, not by type system.

## `sources/bpf-next/arch/hexagon/lib/memset.S`
Purpose: optimized assembly `memset`, with separate implementations for pre-v3 and v3+ cores. Key items: v3+ path uses alignment peeling, 32-byte dcache-zero loops for zero fills, dword loops for general fills, and byte/half/word tails; older path is more conservative. Dependencies/integration: declared in `asm/string.h`, used by boot and core code. Risks/study: zero-fill fast path depends on `dczeroa`; architecture-version split matters for instruction availability.

## `sources/bpf-next/arch/hexagon/lib/modsi3.S`
Purpose: signed 32-bit modulo helper. Key items: `__hexagon_modsi3` reduces on absolute values, then reapplies the dividend sign. Dependencies/integration: compiler runtime support. Risks/study: like `divsi3`, divide-by-zero behavior is not explicit.

## `sources/bpf-next/arch/hexagon/lib/udivsi3.S`
Purpose: unsigned 32-bit division helper. Key items: `__hexagon_udivsi3` computes leading-zero-based alignment and iteratively subtracts shifted divisors while assembling quotient bits. Dependencies/integration: compiler runtime support. Risks/study: no explicit zero-divisor guard.

## `sources/bpf-next/arch/hexagon/lib/umodsi3.S`
Purpose: unsigned 32-bit modulo helper. Key items: `__hexagon_umodsi3` mirrors the shift/subtract strategy but returns the remainder. Dependencies/integration: compiler runtime support. Risks/study: same divisor caveat as above.

## `sources/bpf-next/arch/hexagon/mm/Makefile`
Purpose: MM object list. Key items: `init.o`, `uaccess.o`, `vm_fault.o`, `cache.o`, copy helpers, and `vm_tlb.o`. Integration: defines the Hexagon MM subsystem build. Risks/study: user-copy assembly objects are first-class MM components.

## `sources/bpf-next/arch/hexagon/mm/cache.c`
Purpose: cache maintenance and executable-user copy helpers. Key items: range flush/clean/invalidate loops line by line with interrupts disabled, brutal full-cache kill helper, and `copy_to_user_page()` which flushes icache for executable VMAs. Dependencies/integration: DMA code uses dcache helpers; page mapping code uses icache sync. Risks/study: line-span calculation assumes `end-1` validity; full-cache kill is intentionally discouraged.

## `sources/bpf-next/arch/hexagon/mm/copy_from_user.S`
Purpose: fault-tolerant assembly copy from user. Key items: instantiates `copy_user_template.S` as `raw_copy_from_user` and adds exception-table fixups for load faults, returning uncopied byte counts. Dependencies/integration: exported via `asm/uaccess.h`, used by generic uaccess wrappers and `__clear_user_hexagon`. Risks/study: only load-side faults are recoverable here; fixup label math must stay aligned with the shared template.

## `sources/bpf-next/arch/hexagon/mm/copy_to_user.S`
Purpose: fault-tolerant assembly copy to user. Key items: instantiates the shared template as `raw_copy_to_user` and wires exception-table fixups for store faults. Dependencies/integration: same consumers as `copy_from_user`, but opposite fault model. Risks/study: uncopied-byte accounting is based on destination progress, not source.

## `sources/bpf-next/arch/hexagon/mm/copy_user_template.S`
Purpose: shared assembly template for user-copy routines. Key items: alignment-based 8/4/2/1-byte loops, recursive realignment path when source/destination offsets match, and labels laid out specifically for exception fixups. Dependencies/integration: included by both `copy_from_user.S` and `copy_to_user.S`. Risks/study: label naming (`WXYZ` comment) is part of the fault-fixup contract; edits must preserve that map.

## `sources/bpf-next/arch/hexagon/mm/init.c`
Purpose: architecture memory initialization and protection-map setup. Key items: tracks `bootmem_lastpg`, `__phys_offset`, `max_kernel_seg`, `_dflt_cache_att`, `kmap_generation`; `setup_arch_memory()` sizes RAM from `mem=` or defaults, adds/reserves memblock regions, carves uncached DMA reserve, patches `swapper_pg_dir` entries beyond real memory, and calls `paging_init()`; `protection_map[]` maps `VM_*` flags to PTE bits. Dependencies/integration: central to boot/MM bring-up and DMA pool placement. Risks/study: many assumptions are fixed-width and first-gigabyte-specific; kernel/DMA mappings are rewritten in-place in the segment table.

## `sources/bpf-next/arch/hexagon/mm/uaccess.c`
Purpose: `clear_user` implementation. Key items: `__clear_user_hexagon()` repeatedly copies from `empty_zero_page` to user memory using `raw_copy_to_user`. Dependencies/integration: hooked by `asm/uaccess.h`. Risks/study: performance is acceptable but comments admit `dczero` could be faster.

## `sources/bpf-next/arch/hexagon/mm/vm_fault.c`
Purpose: page-fault handling for the Hexagon VM port. Key items: `do_page_fault()` enables IRQs, finds/validates VMA access by fault type, calls `handle_mm_fault()`, handles retry/oom/sigbus/segv, and for kernel faults searches exception tables before dying; wrappers translate read/write/execute protection faults into canonical causes. Dependencies/integration: called from trap decode, depends on generic MM fault APIs and exception tables used by uaccess. Risks/study: user-mode `SEGV_MAPERR` vs `SEGV_ACCERR` handling is explicit; kernel-mode faults are only tolerated if fixup entries exist.

## `sources/bpf-next/arch/hexagon/mm/vm_tlb.c`
Purpose: VM-backed TLB invalidation implementation. Key items: `flush_tlb_range/page/mm/kernel_range/one` and `tlb_flush_all()` all reduce to `__vmclrmap()`, usually only if the target `mm` matches `current->active_mm`. Dependencies/integration: backs `tlbflush.h` declarations and generic MM invalidation paths. Risks/study: design assumes one active map/TLB view at a time even with SMP threads sharing an MMU.

## `sources/bpf-next/arch/loongarch/Kbuild`
Purpose: top-level LoongArch subdirectory build map. Key items: builds `kernel/`, `mm/`, `net/`, `vdso/`, optional `kvm/`, and marks `boot/` as a clean-only subdir. Integration: architecture build entry. Risks/study: no logic here beyond directory composition.

## `sources/bpf-next/arch/loongarch/Kconfig`
Purpose: main LoongArch architecture configuration. Key items: selects a large set of generic kernel capabilities, defines 32/64-bit kernel choice, page-table layout choices, command-line behavior, firmware/ACPI/EFI/SMP/NUMA/KASLR/toolchain features, alignment policy, and many architecture capability booleans. Dependencies/integration: this is the architectural feature contract for the entire LoongArch port and drives `Makefile` flags such as page size and strict alignment. Risks/study: several options materially affect ABI/build code generation (`32BIT` vs `64BIT`, page-table layout, `ARCH_IOREMAP`, `ARCH_STRICT_ALIGN`, `RELOCATABLE`, `PARAVIRT`).

## `sources/bpf-next/arch/loongarch/Kconfig.debug`
Purpose: debug-time unwinder selection. Key items: offers `UNWINDER_GUESS`, `UNWINDER_PROLOGUE`, and `UNWINDER_ORC`, with ORC depending on `HAVE_OBJTOOL`. Integration: determines stack unwinding strategy for panics, perf, procfs, and lockdep. Risks/study: tradeoff is accuracy vs memory/tooling support.

## `sources/bpf-next/arch/loongarch/Makefile`
Purpose: LoongArch architecture build rules and compiler/linker flags. Key items: chooses default defconfig by host arch, determines output image type (`vmlinux.elf` vs EFI/zboot), configures cross-compile prefixes, ABI/ISA flags for 32/64-bit modes, relocation/explicit-reloc behavior, no-relax flags, objtool/jump-table handling, Rust target flags, relocatable/strict-align options, load address, extra libs/drivers, and `vdso_prepare`. Dependencies/integration: tightly coupled to Kconfig feature bits and boot image rules. Risks/study: this file defines critical codegen constraints; explicit-reloc and direct-access options materially affect assembly/link behavior.

## `sources/bpf-next/arch/loongarch/boot/Makefile`
Purpose: build stripped ELF/EFI boot artifacts and zboot payloads. Key items: strips comment/note/build-id sections, emits `vmlinux.elf` and binary `vmlinux.efi`, sets zboot payload/machine/BFD targets by word size, and includes the generic EFI zboot makefile. Integration: final boot artifact packaging. Risks/study: image transformation is architecture-specific but relies heavily on generic EFI stub infrastructure.

## `sources/bpf-next/arch/loongarch/boot/dts/Makefile`
Purpose: DTB list. Key items: three reference Loongson DTBs are built. Integration: used by `dtbs` target and possibly builtin-DTB flows. Risks/study: only names are visible here, not DTS contents.

## `sources/bpf-next/arch/loongarch/boot/install.sh`
Purpose: `make install` helper for LoongArch kernels. Key items: classifies kernel image names (`vmlinux.elf`, `vmlinux.efi`, `vmlinuz.efi`), rotates old image/System.map/config files, and copies the new ones into the install path. Dependencies/integration: invoked by the top-level `install` target. Risks/study: shell quoting is minimal, so paths with spaces are not handled robustly.

## `sources/bpf-next/arch/loongarch/crypto/Kconfig`
Purpose: empty menu placeholder for LoongArch accelerated crypto. Integration: reserves config namespace and UI placement. Risks/study: no accelerated algorithms are defined in this subset.

## `sources/bpf-next/arch/loongarch/crypto/Makefile`
Purpose: placeholder makefile for LoongArch crypto. Integration: currently builds nothing. Risks/study: empty by design.

## `sources/bpf-next/arch/loongarch/include/asm/Kbuild`
Purpose: header export/generation map. Key items: exports syscall tables, generates `orc_hash.h`, and marks several headers as generic aliases (`mcs_spinlock.h`, `parport.h`, `user.h`, etc.). Integration: shapes installed/generated asm headers. Risks/study: ORC unwinder support depends on this generated header path.

## `sources/bpf-next/arch/loongarch/include/asm/acenv.h`
Purpose: ACPICA environment tweaks. Key items: defines `ACPI_MISALIGNMENT_NOT_SUPPORTED` when `CONFIG_ARCH_STRICT_ALIGN` is enabled. Integration: informs ACPICA about alignment constraints. Risks/study: strict-alignment builds will force more conservative ACPI accesses.

## `sources/bpf-next/arch/loongarch/include/asm/acpi.h`
Purpose: LoongArch ACPI interface declarations. Key items: ACPI-disable flags, `acpi_os_ioremap`, CPU-in-MADT helper, `MAX_CORE_PIC`, wakeup device/core-pic declarations, topology parser, suspend hooks, and `acpi_get_wakeup_address()` returning `loongarch_wakeup_start` when suspend is enabled. Dependencies/integration: binds ACPI core, SMP topology, and suspend/resume. Risks/study: many declarations rely on definitions outside this subset; the header shows LoongArch has custom MADT/Core PIC handling.

## `sources/bpf-next/arch/loongarch/include/asm/addrspace.h`
Purpose: LoongArch virtual/physical address-space constants and mappings. Key items: defines `PHYS_OFFSET`, DMW bases for IO/cache/uncache/writecombine, physical mask width by word size, `TO_PHYS/TO_CACHE/TO_UNCACHE`, `PAGE_OFFSET`, fixed-address top, 32/64-bit range bases, `PHYSADDR`, PCI IO window layout, and `PHYS_LINK_KADDR`. Dependencies/integration: foundational for MM, ioremap, kernel load address, and port IO mapping. Risks/study: many macros are config-word-size dependent; DMW and write-combine bases are part of the hardware memory model.

## `sources/bpf-next/arch/loongarch/include/asm/alternative-asm.h`
Purpose: assembly-side alternative-instruction macros. Key items: `altinstruction_entry`, `ALTERNATIVE`, and `ALTERNATIVE_2` emit `.altinstructions` metadata and padded replacement sequences. Dependencies/integration: used by assembly code that wants feature-based runtime patching, paired with `alternative.h` and patching code elsewhere. Risks/study: descriptor layout must match `struct alt_instr`.

## `sources/bpf-next/arch/loongarch/include/asm/alternative.h`
Purpose: C/inline-asm interface for runtime alternatives patching. Key items: defines packed `struct alt_instr`, exported patching symbols/functions, string-assembly macros that build original/replacement instruction blocks, and `alternative()` / `alternative_2()` inline asm helpers. Dependencies/integration: runtime code applies these patches based on CPU features. Risks/study: replacement lengths must not exceed padded original lengths; this header encodes the binary metadata ABI.

## `sources/bpf-next/arch/loongarch/include/asm/asm-extable.h`
Purpose: exception-table encoding helpers for LoongArch. Key items: exception types (`FIXUP`, `UACCESS_ERR_ZERO`, `BPF`), raw extable entry emitter macros for assembly and C, and packed data-field encoding for error/zero registers in uaccess fixups. Dependencies/integration: used by fault-tolerant assembly and exception-table search logic. Risks/study: register-number encoding relies on `gpr-num.h` helpers; fixup metadata is richer than the simple Hexagon tables.

## `sources/bpf-next/arch/loongarch/include/asm/asm-offsets.h`
Purpose: generated-offset include shim. Key items: just includes `generated/asm-offsets.h`. Integration: stable include path for assembly/C users. Risks/study: no direct logic.

## `sources/bpf-next/arch/loongarch/include/asm/asm-prototypes.h`
Purpose: declarations for assembly-callable low-level functions. Key items: includes several arch subsystems, declares 128-bit runtime helpers when supported, fork return trampolines (`ret_from_fork`, `ret_from_kernel_thread`), and KVM/FPU/LSX/LASX save/restore entry points. Dependencies/integration: assembly and low-level C code share these prototypes. Risks/study: function attributes like `noinstr` and `__no_stack_protector` show these are sensitive entry paths.
