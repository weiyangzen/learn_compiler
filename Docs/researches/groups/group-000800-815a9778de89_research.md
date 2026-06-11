## `sources/bpf-next/arch/openrisc/include/asm/ptrace.h`
- Purpose: kernel-side OpenRISC trap/register frame definition plus helpers for ptrace, syscall restart, stack walking, and return-value access.
- Important symbols: `struct pt_regs` packs `sr/sp/gpr[32]/pc/orig_gpr11`; `STACK_FRAME_OVERHEAD` is the redzone/minimum frame size; `PT_*` constants hardcode assembly-visible offsets.
- Dependencies/integration: includes `spr_defs.h` for `SPR_SR_SM`; offset constants must stay in sync with `entry.S`, `head.S`, `asm-offsets.c`, syscall helpers, and unwinder code.
- Risks/study notes: layout is ABI-critical for exception entry/return; `PT_*` offsets assume 32-bit `long`; comments admit stack-cacheline alignment is imperfect; `regs_get_register()` trusts offsets up to `orig_gpr11` only.

## `sources/bpf-next/arch/openrisc/include/asm/serial.h`
- Purpose: arch override for early serial baud computation.
- Important symbols: `BASE_BAUD` derives from `cpuinfo_or1k[smp_processor_id()].clock_frequency / 16`.
- Dependencies/integration: used by generic 8250 early console path; depends on CPU clock already populated in `cpuinfo_or1k`.
- Risks/study notes: wrong DT clock frequency breaks early console timing; SMP access uses current CPU clock, so per-CPU heterogeneity would matter.

## `sources/bpf-next/arch/openrisc/include/asm/setup.h`
- Purpose: exposes early arch setup entrypoint.
- Important symbols: `void __init or1k_early_setup(void *fdt);`
- Dependencies/integration: called from `head.S` after MMU enable and before `start_kernel`.
- Risks/study notes: contract is early-boot only; FDT pointer may be NULL and implementation handles fallback.

## `sources/bpf-next/arch/openrisc/include/asm/smp.h`
- Purpose: SMP CPU-ID helpers and IPI/TLB-call plumbing declarations.
- Important symbols: `raw_smp_processor_id()`, `hard_smp_processor_id()`, `set_smp_cross_call()`, `handle_IPI()`.
- Dependencies/integration: uses `current_thread_info()->cpu` and `mfspr(SPR_COREID)`; implemented mainly in `kernel/smp.c`.
- Risks/study notes: `raw_smp_processor_id()` assumes `thread_info.cpu` stays authoritative; hard vs raw IDs can diverge if logical/physical mappings change.

## `sources/bpf-next/arch/openrisc/include/asm/spr.h`
- Purpose: thin inline asm wrappers for OpenRISC SPR reads/writes.
- Important symbols: `mtspr`, `mtspr_off`, `mfspr`, `mfspr_off`.
- Dependencies/integration: foundational for timer, MMU, cache, interrupt, and SMP code; paired with `spr_defs.h` numeric register constants.
- Risks/study notes: uses `"K"` constraints for immediates; no memory clobbers, so callers must provide ordering where needed.

## `sources/bpf-next/arch/openrisc/include/asm/spr_defs.h`
- Purpose: central register map and bitfield catalog for OpenRISC SPRs.
- Important symbols: group bases (`SPRGROUP_*`), key registers (`SPR_SR`, `SPR_TTMR`, `SPR_COREID`, TLB/cache regs), and many bit masks such as `SPR_SR_*`, `SPR_UPR_*`.
- Dependencies/integration: consumed almost everywhere in arch code, especially assembly paths and MMU/cache/timer setup.
- Risks/study notes: this is effectively hardware ABI; mistakes here corrupt low-level behavior globally. Some comments reflect simulator heritage and legacy naming.

## `sources/bpf-next/arch/openrisc/include/asm/string.h`
- Purpose: advertises arch-provided `memset`/`memcpy`.
- Important symbols: `__HAVE_ARCH_MEMSET`, `__HAVE_ARCH_MEMCPY`, extern prototypes.
- Dependencies/integration: implementations live in `arch/openrisc/lib`.
- Risks/study notes: kernel will prefer these over generic routines, so correctness/perf issues propagate widely.

## `sources/bpf-next/arch/openrisc/include/asm/syscall.h`
- Purpose: OpenRISC syscall register ABI helpers for tracing/seccomp/audit/common syscall code.
- Important symbols: syscall number/result live in `orig_gpr11`/`gpr[11]`; args are `gpr[3..8]`; `syscall_set_return_value()` uses GNU `?:`.
- Dependencies/integration: depends on `pt_regs` layout and `memcpy`; used by generic syscall instrumentation.
- Risks/study notes: rollback semantics assume syscall nr is mirrored in `gpr11`; any register ABI change would ripple here and through `entry.S`.

## `sources/bpf-next/arch/openrisc/include/asm/syscalls.h`
- Purpose: prototypes for arch-specific syscall entry wrappers.
- Important symbols: `sys_or1k_atomic`, `__sys_clone`, `__sys_clone3`, `__sys_fork`.
- Dependencies/integration: wrappers are defined in `entry.S`; generic syscalls header is included afterward.
- Risks/study notes: wrapper signatures must exactly match syscall table and register calling convention.

## `sources/bpf-next/arch/openrisc/include/asm/text-patching.h`
- Purpose: public declaration for runtime single-instruction patching.
- Important symbols: `int patch_insn_write(void *addr, u32 insn);`
- Dependencies/integration: used by jump-label support and likely other runtime text modifiers.
- Risks/study notes: contract is minimal; callers must know instruction encoding and alignment rules from implementation.

## `sources/bpf-next/arch/openrisc/include/asm/thread_info.h`
- Purpose: low-level per-thread state shared with assembly entry/switch code.
- Important symbols: `struct thread_info` contains `task`, `flags`, `cpu`, `preempt_count`, zero-length `supervisor_stack`, `ksp`; flag bits `TIF_*` and masks `_TIF_*`.
- Dependencies/integration: assembly uses fixed offsets generated by `asm-offsets.c`; `current_thread_info_reg` is pinned to `r10`.
- Risks/study notes: layout changes are dangerous because `head.S`/`entry.S` assume exact offsets; `THREAD_SIZE` is one page; `_TIF_WORK_MASK` deliberately excludes syscall trace and single-step.

## `sources/bpf-next/arch/openrisc/include/asm/time.h`
- Purpose: timer/clockevent API declarations.
- Important symbols: `openrisc_clockevent_init`, `openrisc_timer_set`, `openrisc_timer_set_next`, and SMP counter sync hooks.
- Dependencies/integration: implemented in `kernel/time.c` and `kernel/sync-timer.c`.
- Risks/study notes: names expose direct hardware programming interface, so callers bypassing clockevents need care.

## `sources/bpf-next/arch/openrisc/include/asm/timex.h`
- Purpose: cycle counter accessor and timer capability markers.
- Important symbols: `get_cycles()` reads `SPR_TTCR`; `CLOCK_TICK_RATE 1000`; `ARCH_HAS_READ_CURRENT_TIMER`.
- Dependencies/integration: depends on SPR timer registers and generic timex.
- Risks/study notes: duplicate `#define get_cycles get_cycles` is odd but harmless; cycle source is only 32-bit and wraps.

## `sources/bpf-next/arch/openrisc/include/asm/tlb.h`
- Purpose: declares OpenRISC uses generic TLB gather helpers, with comment documenting lack of efficient range flush.
- Important symbols: no arch code beyond includes.
- Dependencies/integration: pulls in `asm-generic/tlb.h`.
- Risks/study notes: comment explains policy: range flushes collapse to mm flushes elsewhere.

## `sources/bpf-next/arch/openrisc/include/asm/tlbflush.h`
- Purpose: TLB flush API declarations and UP/SMP dispatch layer.
- Important symbols: `local_flush_tlb_*`, `flush_tlb*`, `flush_tlb_kernel_range()`.
- Dependencies/integration: implementations in `mm/tlb.c` and SMP wrappers in `kernel/smp.c`; `flush_tlb()` uses `current->mm`.
- Risks/study notes: `flush_tlb_kernel_range()` passes `NULL` VMA and relies on implementation tolerating that.

## `sources/bpf-next/arch/openrisc/include/asm/uaccess.h`
- Purpose: user-memory access primitives, inline asm fault fixups, bulk copy/clear API.
- Important symbols: `get_user`/`put_user`, `__get_user_asm*`, `__put_user_asm*`, `raw_copy_{to,from}_user`, `clear_user`.
- Dependencies/integration: relies on exception tables, `access_ok`, OpenRISC load/store mnemonics, and assembly helpers in `lib/string.S`.
- Risks/study notes: extremely ABI-sensitive; 64-bit transfers are synthesized as two 32-bit ops; comments still mention PowerPC/shared address-space history; inline asm omits memory clobbers intentionally.

## `sources/bpf-next/arch/openrisc/include/asm/unistd.h`
- Purpose: arch syscall feature toggles before importing UAPI numbers.
- Important symbols: `__ARCH_WANT_STAT64`, `__ARCH_WANT_SYS_FORK`, `__ARCH_WANT_SYS_CLONE`, `__ARCH_WANT_TIME32_SYSCALLS`.
- Dependencies/integration: shapes generic syscall table generation.
- Risks/study notes: these opts preserve older ABI expectations, including 32-bit time syscalls.

## `sources/bpf-next/arch/openrisc/include/asm/unwinder.h`
- Purpose: arch stack unwinder interface.
- Important symbols: `unwind_stack(void *data, unsigned long *stack, void (*trace)(...))`.
- Dependencies/integration: used by traps and stacktrace code; implemented in `kernel/unwinder.c`.
- Risks/study notes: reliability semantics are delegated through callback’s `reliable` flag.

## `sources/bpf-next/arch/openrisc/include/asm/vmalloc.h`
- Purpose: placeholder arch vmalloc header.
- Important symbols: none.
- Dependencies/integration: exists to satisfy include structure.
- Risks/study notes: empty header implies no OpenRISC-specific vmalloc overrides here.

## `sources/bpf-next/arch/openrisc/include/uapi/asm/Kbuild`
- Purpose: UAPI export rules for OpenRISC asm headers.
- Important symbols: exports generated syscall header `unistd_32.h`; marks `ucontext.h` generic.
- Dependencies/integration: used by kernel header installation tooling.
- Risks/study notes: syscall header naming confirms 32-bit userspace ABI surface.

## `sources/bpf-next/arch/openrisc/include/uapi/asm/byteorder.h`
- Purpose: userspace-visible endianness declaration.
- Important symbols: includes big-endian byteorder header.
- Dependencies/integration: informs libc/toolchain/kernel UAPI consumers.
- Risks/study notes: hard-codes big-endian ABI even if hardware may support little-endian mode.

## `sources/bpf-next/arch/openrisc/include/uapi/asm/elf.h`
- Purpose: userspace ELF ABI definitions for OpenRISC.
- Important symbols: relocation enums `R_OR1K_*`, `elf_gregset_t`, `elf_fpregset_t`, `ELF_ARCH/CLASS/DATA`.
- Dependencies/integration: uses `struct user_regs_struct` from UAPI ptrace; relocation constants feed module loader and toolchains.
- Risks/study notes: keeps old `OR32` aliases for compatibility; declares `ELFDATA2MSB`, reinforcing big-endian user ABI.

## `sources/bpf-next/arch/openrisc/include/uapi/asm/param.h`
- Purpose: userspace-visible exec page size plus generic params.
- Important symbols: `EXEC_PAGESIZE 8192`.
- Dependencies/integration: matches OpenRISC 8 KiB page assumption elsewhere.
- Risks/study notes: ABI-visible page size matters for loaders and mmap behavior expectations.

## `sources/bpf-next/arch/openrisc/include/uapi/asm/ptrace.h`
- Purpose: userspace register-set ABI for ptrace/signal/core dumps.
- Important symbols: `struct user_regs_struct` with `gpr[32], pc, sr`; `struct __or1k_fpu_state` with only `fpcsr`.
- Dependencies/integration: kernel `ptrace.c`, `sigcontext.h`, and ELF core code serialize to this layout.
- Risks/study notes: notably omits `orig_gpr11`; FPU ABI exports control/status only because FP regs share GPR file in this port.

## `sources/bpf-next/arch/openrisc/include/uapi/asm/sigcontext.h`
- Purpose: user-visible signal frame machine context.
- Important symbols: `struct sigcontext { struct user_regs_struct regs; union { fpcsr; oldmask; }; }`.
- Dependencies/integration: consumed by `kernel/signal.c`.
- Risks/study notes: `regs` must remain first; union keeps historical `oldmask` slot even though marked unused.

## `sources/bpf-next/arch/openrisc/include/uapi/asm/unistd.h`
- Purpose: userspace syscall-number include wrapper.
- Important symbols: includes `asm/unistd_32.h`.
- Dependencies/integration: installed UAPI ABI entry.
- Risks/study notes: confirms single 32-bit syscall numbering surface.

## `sources/bpf-next/arch/openrisc/kernel/Makefile`
- Purpose: selects built-in OpenRISC kernel objects and feature-gated units.
- Important symbols: core objects (`head.o`, `entry.o`, `time.o`, etc.), optional `jump_label.o`, `smp.o`, `module.o`, `prom.o`, always `patching.o`.
- Dependencies/integration: build graph for arch kernel directory; `vmlinux.lds` is generated via `always-*`.
- Risks/study notes: recent additions like `cacheinfo.o`, `patching.o`, `jump_label.o` indicate newer feature work.

## `sources/bpf-next/arch/openrisc/kernel/asm-offsets.c`
- Purpose: emits C-derived offsets/constants for assembly.
- Important symbols: `TI_*`, `TASK_*`, `PT_SIZE`, `INT_FRAME_SIZE`, `NUM_USER_SEGMENTS`.
- Dependencies/integration: feeds `asm-offsets.h` consumed heavily by `entry.S` and `head.S`.
- Risks/study notes: any `thread_info`/`pt_regs` change must be mirrored by regenerating and reviewing these offsets.

## `sources/bpf-next/arch/openrisc/kernel/cacheinfo.c`
- Purpose: populates Linux generic cacheinfo from OpenRISC SPR config registers.
- Important symbols: `init_cache_level()`, `populate_cache_leaves()`, helper `ci_leaf_init()`.
- Dependencies/integration: depends on `cpuinfo_or1k`, `mfspr(SPR_{D,I}CCFGR)`, generic cacheinfo APIs.
- Risks/study notes: uses `cpu_cache_is_present(SPR_UPR_DCP/ICP)` as a boolean helper even though the helper takes a mask constant; sizing logic assumes encoding formulas in SPR docs; logs directly to kernel info.

## `sources/bpf-next/arch/openrisc/kernel/dma.c`
- Purpose: cache/TLB attribute management for uncached DMA mappings and explicit sync.
- Important symbols: `arch_dma_set_uncached`, `arch_dma_clear_uncached`, `arch_sync_dma_for_device`, PTE walkers toggling `_PAGE_CI`.
- Dependencies/integration: uses page-table walking, local cache flush/invalidate, and kernel TLB flush.
- Risks/study notes: `page_set_nocache()` flushes D-cache via `__pa(addr)`/`__pa(next)` on virtual walker addresses, so correctness depends on direct mapping assumptions; bidirectional DMA intentionally leaves sync to callers.

## `sources/bpf-next/arch/openrisc/kernel/entry.S`
- Purpose: main exception, syscall, return-to-user, and context-switch assembly path.
- Important symbols: `RESTORE_ALL`, `EXCEPTION_ENTRY`, `_sys_call_handler`, `_work_pending`, `_switch`, `ret_from_fork`, `sys_or1k_atomic`.
- Dependencies/integration: tightly coupled to `pt_regs`/`thread_info` offsets, C handlers in traps/fault/signal/time, syscall table, and trace IRQ infrastructure.
- Risks/study notes: this is the hottest and most fragile file. It intentionally saves only subsets of registers on syscall fast path, so wrappers for fork/clone save extras. Delay-slot/page-fault decoding and restart logic are nontrivial. Comments document several known compromises and historical workarounds.

## `sources/bpf-next/arch/openrisc/kernel/head.S`
- Purpose: reset vector table, early boot, MMU/cache bring-up, boot/real TLB miss handlers, emergency UART debugging, secondary CPU bootstrap.
- Important symbols: `EXCEPTION_HANDLE`, `_start`, `_flush_tlb`, `_ic_enable`, `_dc_enable`, `boot_{d,it}lb_miss_handler`, `dtlb_miss_handler`, `itlb_miss_handler`, `_emergency_*`.
- Dependencies/integration: depends on linker script placement, `asm-offsets.h`, early FDT setup, `current_pgd`, per-CPU current-thread storage, and fixed exception vector addresses.
- Risks/study notes: extremely hardware-coupled and full of physical/virtual address transitions. Self-modifies exception vectors later in `mm/init.c`. Several code paths assume two-level page tables, 8 KiB pages, and specific TLB encodings. Debug UART routines can perturb normal early console.

## `sources/bpf-next/arch/openrisc/kernel/irq.c`
- Purpose: basic interrupt flag save/restore and IRQ domain initialization.
- Important symbols: `arch_local_save_flags`, `arch_local_irq_restore`, `init_IRQ`.
- Dependencies/integration: uses `mfspr/mtspr(SPR_SR)` and generic `irqchip_init`.
- Risks/study notes: only manipulates `IEE|TEE` bits; callers expecting full SR restoration need to know that.

## `sources/bpf-next/arch/openrisc/kernel/jump_label.c`
- Purpose: OpenRISC static-key runtime patching backend.
- Important symbols: `arch_jump_label_transform_queue`, `arch_jump_label_transform_apply`.
- Dependencies/integration: depends on jump-entry helpers, `patch_insn_write`, `OPENRISC_INSN_NOP`, and global CPU sync.
- Risks/study notes: encodes `l.j` as a 26-bit immediate patch and warns on out-of-range offsets; early boot bypasses normal patcher with `copy_to_kernel_nofault`, so cache coherence relies on boot context assumptions.

## `sources/bpf-next/arch/openrisc/kernel/module.c`
- Purpose: RELA relocation handler for loadable modules.
- Important symbols: `apply_relocate_add()` handles `R_OR1K_32`, low/high-in-insn, relative-26, pcrel, `AHI16`, `SLO16`.
- Dependencies/integration: uses relocation constants from UAPI ELF header; runs during module load.
- Risks/study notes: unsupported relocations only log an error and continue through loop; bitfield rewriting for split immediates is architecture-specific and easy to get wrong.

## `sources/bpf-next/arch/openrisc/kernel/or32_ksyms.c`
- Purpose: exports compiler helper routines and a few arch memory/usercopy helpers to modules.
- Important symbols: `DECLARE_EXPORT(__udivsi3...)`, exports `__copy_tofrom_user`, `__clear_user`, `memset`.
- Dependencies/integration: lets modules link against libgcc-style helpers and arch routines.
- Risks/study notes: export surface is intentionally small; missing exports would break module link/load.

## `sources/bpf-next/arch/openrisc/kernel/patching.c`
- Purpose: low-level runtime text poking via temporary fixmap mapping.
- Important symbols: `patch_map`, `__patch_insn_write`, `patch_insn_write`, `patch_lock`.
- Dependencies/integration: depends on fixmap support, `core_kernel_text()`, `vmalloc_to_page()`, icache invalidation.
- Risks/study notes: only patches 4-byte aligned single instructions; maps text writable through fixmap and invalidates icache on mapped alias, so correctness depends on coherent physical targeting and sufficient synchronization.

## `sources/bpf-next/arch/openrisc/kernel/process.c`
- Purpose: process/thread machine hooks: reboot/poweroff, idle, `copy_thread`, `start_thread`, context switch wrapper, ELF dump.
- Important symbols: `current_thread_info_set[NR_CPUS]`, `copy_thread()`, `__switch_to()`, `dump_elf_thread()`.
- Dependencies/integration: interlocks with `entry.S` `_switch`/`ret_from_fork`, FPU save/restore, `thread_info.ksp`, and signal/exec setup.
- Risks/study notes: new-thread stack layout uses two `pt_regs` frames separated by redzones; kernel threads rely on `gpr20/gpr22` convention; `dump_elf_thread()` writes extra trailing zeros beyond exported UAPI core set.

## `sources/bpf-next/arch/openrisc/kernel/prom.c`
- Purpose: early device-tree scan wrapper.
- Important symbols: `early_init_devtree(void *params)`.
- Dependencies/integration: calls `early_init_dt_scan` and enables memblock resize; invoked from early setup.
- Risks/study notes: assumes `params` is already reachable and passes both virtual and physical pointer forms.

## `sources/bpf-next/arch/openrisc/kernel/ptrace.c`
- Purpose: regset implementation, register offset lookup helpers, syscall trace hooks, and ptrace detach handling.
- Important symbols: `genregs_get/set`, optional `fpregs_get/set`, `user_or1k_native_view`, `regs_query_register_offset`, `regs_get_kernel_stack_nth`, `do_syscall_trace_enter/leave`.
- Dependencies/integration: tied to UAPI `user_regs_struct`, `pt_regs`, audit, generic regset/core-dump code, and thread flags.
- Risks/study notes: userspace may not modify `sr`; general regset exports `r0` as zero regardless of internal frame. Stack-nth helper only checks same stack-page window, not semantic validity.

## `sources/bpf-next/arch/openrisc/kernel/setup.c`
- Purpose: main architecture setup: memory reservation, CPU info, FDT selection, delay calibration, `/proc/cpuinfo`.
- Important symbols: `setup_memory`, `cpuinfo_or1k`, `setup_cpuinfo`, `or1k_early_setup`, `calibrate_delay`, `setup_arch`, `cpuinfo_op`.
- Dependencies/integration: depends on memblock, DT CPU nodes, SPR feature registers, jump labels, paging init.
- Risks/study notes: `extract_value_bits()` is suspicious: `(0 << width)` always yields zero, so helper is broken if used later; fallback clock-frequency warning omits actual default assignment. Output labels for `immu`/`dmmu` in `/proc/cpuinfo` appear swapped.

## `sources/bpf-next/arch/openrisc/kernel/signal.c`
- Purpose: signal frame construction/restoration, `rt_sigreturn`, and return-to-user pending-work handling.
- Important symbols: `struct rt_sigframe`, `restore_sigcontext`, `setup_rt_frame`, `do_signal`, `do_work_pending`.
- Dependencies/integration: depends on UAPI `sigcontext/ucontext`, `pt_regs` ABI, FPU save/restore, syscall restart conventions, and `entry.S` work-pending path.
- Risks/study notes: signal trampoline bytes are hand-encoded instructions in user stack; `restore_sigcontext()` copies raw GPR block directly and then masks off supervisor bit. Restart logic must stay aligned with syscall entry path.

## `sources/bpf-next/arch/openrisc/kernel/smp.c`
- Purpose: SMP boot, IPI dispatch, stop/reschedule callouts, and SMP-wide TLB/icache shootdowns.
- Important symbols: `secondary_release`, `secondary_thread_info`, `__cpu_up`, `secondary_start_kernel`, `handle_IPI`, `set_smp_cross_call`, `flush_tlb_*`.
- Dependencies/integration: coordinates with `head.S` secondary boot path, timer sync, `current_pgd`, generic CPU hotplug/startup code, and irqchip-provided cross-call callback.
- Risks/study notes: boot protocol is minimal and timing-sensitive. TLB flushes use synchronous IPIs. CPU bring-up fails hard if cross-call hook is unset.

## `sources/bpf-next/arch/openrisc/kernel/stacktrace.c`
- Purpose: glue from unwinder to generic stack trace collection APIs.
- Important symbols: `save_stack_trace`, `save_stack_trace_tsk`, `save_stack_trace_regs`.
- Dependencies/integration: uses `unwind_stack`, task stack refs, `STACK_FRAME_OVERHEAD`, and `pt_regs`.
- Risks/study notes: non-current task unwinding reconstructs SP from saved kernel context frame layout, so any `copy_thread/_switch` stack layout drift breaks it.

## `sources/bpf-next/arch/openrisc/kernel/sync-timer.c`
- Purpose: synchronize per-CPU tick counters during SMP bring-up.
- Important symbols: `synchronise_count_master`, `synchronise_count_slave`, atomics `count_count_start/stop`, `initcount`.
- Dependencies/integration: uses `openrisc_timer_set(_next)`, `get_cycles`, barriers, and local IRQ save/restore.
- Risks/study notes: simple busy-wait barrier protocol assumes only one slave participates per sync call; comments acknowledge small timewarp on CPU0.

## `sources/bpf-next/arch/openrisc/kernel/sys_call_table.c`
- Purpose: materializes syscall dispatch table.
- Important symbols: `sys_call_table[__NR_syscalls]`, remaps `sys_mmap2/sys_clone/sys_clone3/sys_fork` to arch wrappers.
- Dependencies/integration: included by `entry.S` syscall dispatch; table contents come from generated `asm/syscall_table_32.h`.
- Risks/study notes: table is typeless `void *`, conventional in kernel but easy to misuse; wrapper aliases are essential because assembly fast path expects specific entry stubs.

## `sources/bpf-next/arch/openrisc/kernel/time.c`
- Purpose: tick timer clockevent/clocksource implementation and timer interrupt handler.
- Important symbols: `openrisc_timer_set`, `openrisc_timer_set_next`, `openrisc_clockevent_init`, `timer_interrupt`, `openrisc_timer`, `time_init`.
- Dependencies/integration: uses `SPR_TTCR/TTMR`, per-CPU clockevent devices, generic timekeeping, OF clocks, and interrupt entry path.
- Risks/study notes: event timer only has 28-bit period field; interrupt ack simply writes `SPR_TTMR_CR`, clearing pending/enable bits. Clocksource and clockevent share one hardware counter/timer.

## `sources/bpf-next/arch/openrisc/kernel/traps.c`
- Purpose: trap handlers, register/stack dumps, and illegal-instruction emulation for `lwa/swa`.
- Important symbols: `die`, `show_registers`, `do_*` exception handlers, `simulate_lwa`, `simulate_swa`, globals `lwa_flag/lwa_addr`.
- Dependencies/integration: invoked from `entry.S`; uses unwinder, exception tables, signal delivery, FPU state, and uaccess helpers.
- Risks/study notes: `lwa/swa` emulation uses global state, so it is inherently CPU/thread-sensitive unless exceptions cannot interleave dangerously; `in_delay_slot()` may read instruction memory directly; debug output walks stack/code with fault-prone `__get_user`.

## `sources/bpf-next/arch/openrisc/kernel/unwinder.c`
- Purpose: actual stack unwinder, frame-pointer-aware when enabled, raw scan otherwise.
- Important symbols: `struct or1k_frameinfo`, `or1k_frameinfo_valid`, `unwind_stack`.
- Dependencies/integration: relies on stack layout conventions (`fp`, return address, top marker) and `__kernel_text_address`.
- Risks/study notes: frame-pointer mode marks entries reliable only if chained tops match exactly; non-frame-pointer mode reports only unreliable text-address scans.

## `sources/bpf-next/arch/openrisc/kernel/vmlinux.h`
- Purpose: tiny header exposing initrd linker symbols.
- Important symbols: `__initrd_start`, `__initrd_end` under `CONFIG_BLK_DEV_INITRD`.
- Dependencies/integration: used by setup code for reserving/reporting initrd.
- Risks/study notes: pure declaration shim.

## `sources/bpf-next/arch/openrisc/kernel/vmlinux.lds.S`
- Purpose: OpenRISC kernel linker script.
- Important symbols: output format `elf32-or1k`/`elf32-or32`, load base/offset at `PAGE_OFFSET`, section ordering, `_s_kernel_ro/_e_kernel_ro`, init/bss boundaries.
- Dependencies/integration: controls vector placement, page alignment assumptions used by boot/MMU code, and symbols consumed by setup/memory/init assembly.
- Risks/study notes: comments note many hard-coded `8192`/page assumptions. RO/RW section boundaries are important because `mm/init.c` maps kernel text RO after switching TLB handlers.

## `sources/bpf-next/arch/openrisc/lib/Makefile`
- Purpose: builds arch-specific utility routines.
- Important symbols: `delay.o string.o memset.o memcpy.o`.
- Dependencies/integration: feeds exported symbols and overrides declared in asm headers.
- Risks/study notes: both assembly and C implementations coexist; object order can matter for symbol resolution only if duplicates exist elsewhere.

## `sources/bpf-next/arch/openrisc/lib/delay.c`
- Purpose: busy-wait delay implementation based on cycle counter.
- Important symbols: `read_current_timer`, `__delay`, `__const_udelay`, `__udelay`, `__ndelay`.
- Dependencies/integration: depends on `get_cycles()` and `loops_per_jiffy`; exports standard kernel delay helpers.
- Risks/study notes: arithmetic uses 64-bit scaled loops then shifts; precision and wrap behavior depend on 32-bit cycle counter and calibrated `loops_per_jiffy`.

## `sources/bpf-next/arch/openrisc/lib/memcpy.c`
- Purpose: OpenRISC-optimized `memcpy`, with OR1K-1200-specific unrolled path.
- Important symbols: two implementations selected by `CONFIG_OR1K_1200`.
- Dependencies/integration: replaces generic memcpy throughout kernel.
- Risks/study notes: uses `unsigned int` pointer casts for alignment checks, matching 32-bit assumptions. No overlap handling, as expected for `memcpy`. Comments contain typo noise but intent is clear.

## `sources/bpf-next/arch/openrisc/lib/memset.S`
- Purpose: hand-written `memset`.
- Important symbols: word-expanded fill path, byte-alignment prologue, byte tail loop.
- Dependencies/integration: selected by `asm/string.h`.
- Risks/study notes: uses 32-bit word stores after aligning destination; returns original pointer in `r11`. Fast path requires careful reasoning around `r5 <= 7` branch.

## `sources/bpf-next/arch/openrisc/lib/string.S`
- Purpose: exception-table-aware bytewise `__copy_tofrom_user` and `__clear_user`.
- Important symbols: fixup labels `99`, exception table entries mapping faulting load/store sites.
- Dependencies/integration: backs `raw_copy_{to,from}_user` and `clear_user` in `uaccess.h`.
- Risks/study notes: always byte-copies, so correctness is prioritized over performance. Return value is remaining bytes, matching generic kernel contract.

## `sources/bpf-next/arch/openrisc/mm/Makefile`
- Purpose: builds MMU/cache/ioremap pieces.
- Important symbols: `fault.o cache.o tlb.o init.o ioremap.o`.
- Dependencies/integration: arch MM subsystem composition.
- Risks/study notes: no optional objects here; every listed component is core to the port.

## `sources/bpf-next/arch/openrisc/mm/cache.c`
- Purpose: local cache maintenance helpers and icache/dcache synchronization on executable mappings.
- Important symbols: `cpu_cache_is_present`, `local_*cache_*`, `update_cache`.
- Dependencies/integration: uses SPR cache ops, generic page/folio APIs, TLB/cacheflush glue.
- Risks/study notes: `update_cache()` marks folio clean with `PG_dc_clean` and syncs only executable mappings because icache is non-snooping. Correctness depends on page-flag discipline elsewhere.

## `sources/bpf-next/arch/openrisc/mm/fault.c`
- Purpose: main page fault handler, including vmalloc fault synchronization and kernel fault fixup.
- Important symbols: `current_pgd[NR_CPUS]`, `do_page_fault()`.
- Dependencies/integration: works with assembly fault entry, generic VM fault engine, `current_pgd` maintained by `switch_mm`, and exception tables.
- Risks/study notes: vmalloc synchronization is hand-coded for current page-table shape; comment admits historical bugs. The IRQ re-enable test `if (regs->sr && (SPR_SR_IEE | SPR_SR_TEE))` looks wrong as a bit test because `&&` collapses to boolean truthiness.

## `sources/bpf-next/arch/openrisc/mm/init.c`
- Purpose: early page-table construction, kernel RAM mapping, fixmap mapping, and protection map declaration.
- Important symbols: `map_ram`, `paging_init`, `__set_fixmap`, `protection_map`, `mem_init_done`.
- Dependencies/integration: depends on memblock, linker RO boundaries, `swapper_pg_dir`, TLB/cache ops, and self-modifies exception vectors at `0x900/0xa00`.
- Risks/study notes: hard-coded for two-level page tables and 8 KiB pages. Writing new TLB miss vectors directly into mapped text before final RO enforcement is a critical boot transition.

## `sources/bpf-next/arch/openrisc/mm/ioremap.c`
- Purpose: early-safe kernel PTE allocation for `ioremap`.
- Important symbols: `pte_alloc_one_kernel()` switches between slab/page allocator and memblock based on `mem_init_done`.
- Dependencies/integration: plugs into generic page-table allocation path.
- Risks/study notes: solves early-console/early-ioremap bootstrap issue before normal memory init; only kernel PTE path is overridden.

## `sources/bpf-next/arch/openrisc/mm/tlb.c`
- Purpose: local TLB invalidation, `switch_mm`, and MMU-context stubs.
- Important symbols: `local_flush_tlb_all/page/range/mm`, `switch_mm`, `init_new_context`, `destroy_context`, macros deriving TLB set counts from MMU config.
- Dependencies/integration: uses SPR TLB regs and `current_pgd`; SMP wrappers call these locals.
- Risks/study notes: `local_flush_tlb_mm()` currently punts to flush-all due to unresolved bugs. `NUM_DTLB_SETS` mistakenly reads `SPR_IMMUCFGR` rather than `SPR_DMMUCFGR`, suggesting copy/paste fragility.

## `sources/bpf-next/arch/parisc/Kbuild`
- Purpose: top-level PA-RISC subdir build list.
- Important symbols: `obj-y += mm/ kernel/ math-emu/ net/`.
- Dependencies/integration: unrelated architecture subtree included in manifest subset.
- Risks/study notes: only build metadata; no visible linkage to OpenRISC subset.

## `sources/bpf-next/arch/parisc/Kconfig`
- Purpose: PA-RISC architecture configuration matrix.
- Important symbols: massive set of `select`s and core arch booleans (`PARISC`, `CPU_BIG_ENDIAN`, `MMU`, `PGTABLE_LEVELS`, CPU choices, page-size choices, SMP options).
- Dependencies/integration: drives build features for PA-RISC, not OpenRISC.
- Risks/study notes: manifest spillover only. Still useful as contrast: many capability selects (`HAVE_EBPF_JIT`, `TRACE_IRQFLAGS_SUPPORT`, dynamic ftrace) show what a mature arch advertises.

## `sources/bpf-next/arch/parisc/Kconfig.debug`
- Purpose: PA-RISC debug config options.
- Important symbols: `LIGHTWEIGHT_SPINLOCK_CHECK`, `TLB_PTLOCK`.
- Dependencies/integration: debug-only PA-RISC tuning.
- Risks/study notes: unrelated to OpenRISC; included subset does not show corresponding implementation.
