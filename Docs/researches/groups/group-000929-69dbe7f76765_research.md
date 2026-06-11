## `sources/bpf-next/arch/x86/kernel/fpu/xstate.c`
- Purpose: core x86 XSAVE/XRSTOR state management. It enumerates CPU xfeatures, computes kernel/user XSAVE layouts, initializes XCR0/XSS/XFD, converts between internal compacted buffers and user ABI format, and exposes helpers used by signal, ptrace, KVM, coredump, and arch_prctl paths.
- Important symbols/configuration: `xfeature_names[]`, `xsave_cpuid_features[]`, cached layout arrays `xstate_offsets[]`/`xstate_sizes[]`/`xstate_flags[]`, uncompacted traversal order `xfeature_uncompact_order[]`, feature gating via `fpu_kernel_cfg`/`fpu_user_cfg`/`guest_default_cfg`, and init entrypoints `fpu__init_system_xstate()` / `fpu__init_cpu_xstate()`.
- Layout logic: `setup_xstate_cache()` caches CPUID-reported size/offset/flags; `xfeature_get_offset()` handles standard vs compacted format; `xstate_calculate_size()`/`init_xstate_size()` derive kernel/user/default buffer sizes; `paranoid_xstate_size_valid()` cross-checks CPU sizes against C structs and fails XSAVE enablement if mismatched.
- ABI conversion/integration: `__copy_xstate_to_uabi_buf()` and `copy_uabi_to_xstate()` translate between kernel hardware-dependent storage and uncompacted user ABI buffers; they special-case PKRU, validate user headers/MXCSR, and preserve supervisor bits. These are the main bridges for signals, ptrace, and KVM.
- Dynamic features/XFD: `__xfd_enable_feature()`, `fpstate_realloc()`, permission tracking (`xstate_request_perm()`), and `arch_prctl` plumbing implement opt-in growth for dynamic user state (notably AMX-style large states), including sigaltstack size checks before granting permission.
- Risks/study notes: many paths rely on exact CPUID/MSR semantics and buffer alignment; supervisor/independent features are easy to mishandle; `copy_uabi_to_xstate()` iterates all `XFEATURE_MAX` entries and assumes cached offsets/sizes are valid for enabled states; initialization deliberately disables XSAVE on any enumeration inconsistency instead of limping along.

## `sources/bpf-next/arch/x86/kernel/fpu/xstate.h`
- Purpose: internal xstate header for wrappers and small policy helpers around XSAVE/XRSTOR, signal-frame access, XFD tracking, and group permission lookup.
- Important symbols: `xstate_init_xcomp_bv()`, `xstate_get_group_perm()`, `xfeatures_mask_supervisor()`, `xfeatures_mask_independent()`, `update_pkru_in_sigframe()`, `os_xsave()`, `os_xrstor()`, `xsave_to_user_sigframe()`, `xrstor_from_user_sigframe()`, `os_xrstor_safe()`.
- Assembly interface: `XSTATE_OP`, `XSTATE_XSAVE`, and `XSTATE_XRESTORE` abstract instruction selection across `XSAVE`, `XSAVEOPT`, `XSAVEC`, `XSAVES`, `XRSTOR`, and `XRSTORS`, with exception-table handling baked in.
- XFD support: on `CONFIG_X86_64`, `xfd_set_state()` and `xfd_update_state()` synchronize `MSR_IA32_XFD` with `fpstate->xfd`; debug builds additionally validate that XSAVE/XRSTOR masks do not touch unallocated dynamic components.
- Integration role: this file is the thin inline layer consumed by the rest of FPU code, signal code, and restore/save paths; it hides feature selection and ABI details but depends on global state such as `fpu_kernel_cfg`, `init_fpstate`, and current task FPU structures.
- Study note: the signal-frame helpers intentionally force uncompacted user-visible format even when the kernel stores compacted state.

## `sources/bpf-next/arch/x86/kernel/fred.c`
- Purpose: early CPU-side setup for Intel FRED exception/event delivery, including stack-level policy and MSR programming.
- Important symbols/configuration: per-CPU `fred_rsp0`, stack-level constants (`FRED_DB_STACK_LEVEL`, `FRED_NMI_STACK_LEVEL`, `FRED_MC_STACK_LEVEL`, `FRED_DF_STACK_LEVEL`), and `FRED_STKLVL()` bit packing into `MSR_IA32_FRED_STKLVLS`.
- `cpu_init_fred_exceptions()`: initializes `SS` to `__KERNEL_DS`, programs `MSR_IA32_FRED_CONFIG`, zeroes stack-level/RSP1-3 MSRs, restores cached `RSP0`, enables `CR4.FRED`, invalidates the IDT, and disables legacy 32-bit fast syscall capabilities.
- `cpu_init_fred_rsps()`: binds debug/NMI/machine-check/double-fault vectors to FRED stack levels and points RSP1-3 at IST tops.
- Dependencies/integration: relies on `asm_fred_entrypoint_user`, IST helpers, CR4/FRED MSRs, and later CPU entry-area setup. It is part of the exception-entry transition away from IDT-based delivery.
- Risk/study note: comments highlight subtle SS mismatch behavior across context switches before first user entry; this file is mostly policy/MSR wiring, not handler logic.

## `sources/bpf-next/arch/x86/kernel/ftrace.c`
- Purpose: x86 dynamic ftrace text patching, trampoline allocation/update, and function-graph hookup for both normal and regs-saving callsites.
- Important symbols: `ftrace_arch_code_modify_prepare()/post_process()`, `ftrace_make_nop()`, `ftrace_make_call()`, `ftrace_replace_code()`, `ftrace_update_ftrace_func()`, trampoline helpers (`create_trampoline()`, `arch_ftrace_update_trampoline()`, `arch_ftrace_trampoline_func()`), and graph hooks `prepare_ftrace_return()` / `ftrace_graph_func()`.
- Text patching model: verifies existing bytes with `ftrace_verify_code()`, then patches with `text_poke_early()`, `smp_text_poke_batch_add()`, or `smp_text_poke_single()`. `text_mutex` protects against module/livepatch permission races.
- 64-bit dynamic trampolines: clones template code from assembly stubs, rewrites the embedded `function_trace_op` RIP-relative load to point at per-trampoline `ops`, patches the callback call target, and flips permissions with `execmem_alloc_rw()` plus `set_memory_rox()/set_memory_ro()`.
- Function-graph integration: for non-`WITH_ARGS`, patches `ftrace_graph_call`; generic graph return handling uses `prepare_ftrace_return()` and `return_to_handler` assembly glue.
- Dependencies/integration: tightly coupled to `ftrace_32.S`/`ftrace_64.S` layout markers (`ftrace_caller_end`, `ftrace_call`, op-pointer labels, etc.), text patching APIs, retpoline/SLS mitigations, and function graph core.
- Risks/study notes: assembly/C offsets must stay in sync; copied trampoline regions are layout-sensitive; incorrect opcode expectations trigger WARNs and can break live code patching.

## `sources/bpf-next/arch/x86/kernel/ftrace_32.S`
- Purpose: 32-bit assembly trampolines for ftrace entry, regs-saving callbacks, direct-call trampoline, and function-graph return redirection.
- Key entrypoints: `__fentry__`, `ftrace_caller`, `ftrace_regs_caller`, `ftrace_stub_direct_tramp`, `ftrace_graph_caller`, and `return_to_handler`.
- Calling convention details: `ftrace_caller` synthesizes callback arguments from the callsite stack (`ip`, parent IP, `function_trace_op`, optional regs pointer `NULL`); `ftrace_regs_caller` builds a `pt_regs`-like frame on the stack before calling the stub.
- Configuration sensitivity: frame-pointer support changes stack layout via `MCOUNT_FRAME`; `CONFIG_FUNCTION_GRAPH_TRACER` adds graph-specific entry/return glue.
- Integration role: C code patches `ftrace_call` / `ftrace_graph_call`, and expects exact labels and stack semantics from this file.
- Risk/study note: this code is highly stack-layout-sensitive; comments are worth following instruction-by-instruction when debugging 32-bit tracing or unwinding issues.

## `sources/bpf-next/arch/x86/kernel/ftrace_64.S`
- Purpose: 64-bit ftrace assembly implementation for dynamic/static tracing, regs-saving callbacks, direct-call support, and function-graph return handling.
- Key macros/symbols: `save_mcount_regs`, `restore_mcount_regs`, `ftrace_caller`, `ftrace_regs_caller`, `ftrace_call`, `ftrace_regs_call`, `ftrace_stub`, `ftrace_stub_graph`, `return_to_handler`, plus end/op-pointer labels consumed by C trampoline code.
- Stack/register model: `save_mcount_regs` builds a `pt_regs`-compatible frame, preserves frame-pointer chains when enabled, fills callback args in `%rdi/%rsi/%rdx/%rcx`, and allows handlers to rewrite saved `RIP`.
- Dynamic direct-call path: `ftrace_regs_caller` checks `ORIG_RAX`; nonzero values encode direct-call behavior, including a special odd-bit case and a tail-call-like path with RSB rebalance logic.
- Mitigation hooks: uses `CALL_DEPTH_ACCOUNT`, `ANNOTATE_NOENDBR`, retpoline-safe returns, and alternative sequences for call-depth / straight-line-speculation handling.
- Integration role: exact byte layout is copied into allocated trampolines by `ftrace.c`; labels such as `ftrace_caller_op_ptr`, `ftrace_regs_caller_jmp`, and `_end` markers are ABI-like contracts with the C side.
- Risk/study note: any layout change here can silently break runtime-generated trampolines; comments explicitly warn that the copied region is fragile.

## `sources/bpf-next/arch/x86/kernel/head32.c`
- Purpose: early 32-bit C boot support after assembly entry, including subarch setup and early page-table construction helpers.
- Important functions: `i386_start_kernel()`, `mk_early_pgtbl_32()`, `init_map()`, and optional `zap_early_initrd_mapping()` for `CONFIG_MICROCODE_INITRD32`.
- Boot flow: sets early IDT handlers, loads BSP microcode, sanitizes boot params, applies subarch-specific early setup, initializes CR4 shadow, then enters `start_kernel()`.
- Page-table logic: `mk_early_pgtbl_32()` builds lowmem identity + `PAGE_OFFSET` mappings immediately beyond `__brk_base`, updates `max_pfn_mapped` and `_brk_end`, and optionally maps the early initrd while recording PTE ranges for later teardown.
- Dependencies/integration: paired with `head_32.S`; relies on static page-table arrays (`initial_page_table`/`initial_pg_pmd`) and boot params layout.
- Study note: the code is explicitly careful to work before normal virtual memory helpers are available.

## `sources/bpf-next/arch/x86/kernel/head64.c`
- Purpose: early 64-bit C boot support for dynamic page-table creation, early fault handling, boot-parameter copying, SME/TDX/KASAN sequencing, and transfer into generic kernel init.
- Important symbols: `early_dynamic_pgts`, `next_early_pgt`, `early_pmd_flags`, LA57 globals (`__pgtable_l5_enabled`, `pgdir_shift`, `ptrs_per_p4d`), address-base globals (`page_offset_base`, `vmalloc_base`, `vmemmap_base`).
- Page-table management: `__early_make_pgtable()` allocates early P4D/PUD/PMD pages out of `early_dynamic_pgts`; on exhaustion it calls `reset_early_page_tables()` and retries. `do_early_exception()` uses this to resolve early page faults on demand.
- Boot flow: `x86_64_start_kernel()` clears BSS, resets trampoline mappings, initializes SME/KASAN/TDX/IDT/microcode in a strict order, copies sanitized boot data, then jumps into reservation setup and eventually `start_kernel()`.
- Dependencies/integration: deeply tied to `head_64.S`, early exception handlers, SME/SEV/TDX boot code, and early page-table symbols exported from assembly.
- Risks/study notes: ordering is critical; comments explicitly justify why #PF setup, KASAN, TLB flushes, and boot-data copies happen when they do.

## `sources/bpf-next/arch/x86/kernel/head_32.S`
- Purpose: 32-bit low-level boot entry for BSP and APs, covering segment setup, BSS clearing, early boot param copy, page-table activation, CPU feature probing, GDT/IDT bootstrap, and early exception handlers.
- Key entrypoints/symbols: `startup_32`, `startup_32_smp`, `early_idt_handler_array`, `early_ignore_irq`, `initial_page_table`/`initial_pg_pmd`, `swapper_pg_dir`, `boot_gdt`, `early_gdt_descr`, and `initial_code`.
- Boot responsibilities: copies boot params/command line before building early page tables, enables CR4 features and NX when available, switches from physical to virtual stack, seeds `new_cpu_data`, reloads a proper GDT, and finally calls through `initial_code` (default `i386_start_kernel`).
- Early fault path: `early_idt_handler_array` normalizes exception frames and funnels to `early_fixup_exception`; `early_ignore_irq` logs unexpected interrupts if printk is available.
- Configuration sensitivity: PAE/PTI/XEN/OLPC all affect layout or behavior; large data blocks define the initial page tables used during the very first paging switch.
- Risk/study note: this is pre-C-runtime code, so all memory references and segment assumptions are deliberate and easy to break.

## `sources/bpf-next/arch/x86/kernel/head_64.S`
- Purpose: 64-bit low-level entry from bootloader/compressed kernel/trampoline, including CR3/page-table fixups, GDT/IDT setup, SME/SEV handling, AP bringup, and early exception stubs.
- Key entrypoints: `startup_64`, `secondary_startup_64`, `secondary_startup_64_no_verify`, `common_startup_64`, `soft_restart_cpu`, `vc_boot_ghcb`, `vc_no_ghcb`, and `early_idt_handler_array`.
- Boot flow: preserves boot params in `%r15`, clears GSBASE, installs temporary GDT/IDT, optionally enables SME, runs `verify_cpu`, computes relocation delta, fixes early page tables via `__pi___startup_64`, switches to `early_top_pgt`, and jumps to `common_startup_64`.
- AP/common startup: rebuilds CR4 with selective preservation, restores PGE, identifies CPU number/APIC ID for SMP, switches to per-CPU stacks and GDT/GSBASE, enables EFER.SCE/NX when appropriate, then calls `initial_code` (default `x86_64_start_kernel`).
- Data/layout role: defines `early_top_pgt`, `early_dynamic_pgts`, `init_top_pgt`, kernel/fixmap page-table hierarchy, `phys_base`, and `smpboot_control`; these are consumed heavily by `head64.c`.
- Risks/study notes: heavy interaction with SEV/TDX, APIC mode, PTI alignment, and unwind annotations; comments show many paths exist solely because identity mappings disappear very early.

## `sources/bpf-next/arch/x86/kernel/hpet.c`
- Purpose: HPET discovery, validation, clocksource/clockevent registration, MSI-backed per-CPU timers, `/dev/hpet` channel reservation, suspend/resume handling, and optional RTC emulation.
- Important state: global `hpet_address`, `hpet_blockid`, `hpet_msi_disable`, `hpet_virt_address`, `hpet_base` (channels/modes), `hpet_freq`, `hpet_legacy_int_enabled`, and boot params `boot_hpet_disable` / `hpet_force_user` / `hpet_verbose`.
- Bringup flow: `hpet_enable()` maps registers, validates config/counter/period, sanitizes global and per-channel config, registers `clocksource_hpet`, and if legacy routing exists installs a global clockevent on channel 0. `hpet_late_init()` later reserves `/dev/hpet` timers and MSI clockevents and registers CPU hotplug callbacks.
- MSI integration: on x86 local APIC systems it creates an MSI irqdomain, allocates interrupt vectors per channel, sets up `request_irq()` handlers, and uses per-CPU `cpu_hpet_channel` bookkeeping to provide per-CPU clockevents.
- RTC emulation: if enabled, channel 1 emulates RTC update/alarm/periodic interrupts using HPET oneshot programming, `mc146818_get_time()`, and a registered `rtc_irq_handler`.
- Heuristics/risks: contains several platform workarounds, including broken config-register readiness, non-counting HPET detection, and Intel PC10 force-disable because HPET stops in deep package C-states. Comments explicitly describe legacy periodic-mode oddities and chipset bugs.
- Study note: this file mixes clocksource, clockevent, MSI, legacy IRQ, and RTC-emulation concerns; the `mode` field in `struct hpet_channel` is the main ownership classifier.

## `sources/bpf-next/arch/x86/kernel/hw_breakpoint.c`
- Purpose: x86 hardware breakpoint backend for perf/ptrace/KVM using CPU debug registers DR0-DR7.
- Important symbols/state: per-CPU `cpu_dr7`, `cpu_debugreg[]`, `bp_per_reg[]`; encoders `__encode_dr7()` / `encode_dr7()` / `decode_dr7()`; install/uninstall paths `arch_install_hw_breakpoint()` / `arch_uninstall_hw_breakpoint()`.
- Parsing/validation: `arch_build_bp_info()` and `hw_breakpoint_arch_parse()` translate generic perf attrs into x86 debug-register encodings, enforce length/alignment, reject CPU-entry-area overlaps, and gate AMD range breakpoints on `X86_FEATURE_BPEXT`.
- Safety constraints: `within_cpu_entry()` blocks breakpoints over CPU entry area, GDT/TSS, TLB state, and per-CPU debug state to avoid recursive or catastrophic debug traps during entry code.
- Exception handling: `hw_breakpoint_handler()` inspects DR6 trap bits, calls `perf_bp_event()` for matching per-CPU breakpoints, sets RF for execute breakpoints, and leaves combined/user cases to `do_debug()`. Exported `hw_breakpoint_restore()` restores CPU debug registers, including KVM use.
- Risks/study notes: ordering barriers around DR7 vs `cpu_dr7` are there for NMI consistency; execute breakpoints are treated differently from data breakpoints because they fault rather than trap.

## `sources/bpf-next/arch/x86/kernel/i8237.c`
- Purpose: suspend/resume support for the legacy 8237A DMA controller used by ISA/LPC DMA.
- Important functions: `i8237A_resume()` reinitializes both DMA controllers, clears channel addresses/counts, and re-enables cascade channel 4; `i8237A_init_ops()` decides whether the platform even has usable legacy DMA and registers a syscore resume hook.
- Platform gating: skips registration if DMA ports appear absent (`0xFF` reads) or on newer firmware/platform combinations where legacy devices are not expected.
- Integration role: this is narrow syscore glue; allocation/use of DMA channels lives elsewhere (`kernel/dma.c`, `asm/dma.h`).
- Study note: resume logic is intentionally minimal and only restores controller defaults needed for later ISA/LPC use.

## `sources/bpf-next/arch/x86/kernel/i8253.c`
- Purpose: PIT/i8253 clockevent setup and optional 32-bit PIT clocksource registration.
- Important state: `global_clock_event` points at whichever global timer backend is active (HPET or PIT).
- Logic: `use_pit()` suppresses PIT when TSC/APIC timer calibration can avoid it; `pit_timer_init()` either disables a now-useless PIT or initializes the i8253 clockevent and publishes it as `global_clock_event`.
- 32-bit only: `init_pit_clocksource()` registers PIT as a clocksource only on UP without HPET and while the PIT clockevent remains periodic.
- Integration role: this is the fallback timer path underneath broader x86 timekeeping.
- Risk/study note: a key design goal is avoiding pointless PIT interrupts under VMMs or modern chipsets.

## `sources/bpf-next/arch/x86/kernel/i8259.c`
- Purpose: legacy 8259A PIC implementation, including mask/unmask/ack, init/probe, suspend/resume/shutdown, and runtime selection of real vs null legacy PIC backends.
- Important state: `cached_irq_mask`, `io_apic_irqs`, `i8259A_lock`, `i8259A_chip`, `legacy_pic`, `default_legacy_pic`, `null_legacy_pic`, `pcat_compat`.
- IRQ handling: `mask_8259A_irq()`, `unmask_8259A_irq()`, `mask_and_ack_8259A()` implement the fragile PIC sequencing, including lightweight and slow-path spurious IRQ detection with ISR probing.
- Initialization/probing: `probe_8259A()` checks for presence unless ACPI PCAT compatibility says to assume it; `init_8259A()` programs ICWs, vector bases, AEOI mode, and restores masks.
- Power management: syscore ops save/restore ELCR trigger configuration and reinitialize the PIC on resume.
- Integration role: supplies the `legacy_pic` abstraction consumed by IRQ init; mixed PIC/IO-APIC setups use `io_apic_irqs` and `make_8259A_irq()` to switch routing.
- Study note: comments document why some legacy behavior is preserved even when modern interrupt hardware exists.

## `sources/bpf-next/arch/x86/kernel/ibt_selftest.S`
- Purpose: minimal IBT/selftest assembly used to deliberately branch to a no-ENDBR target and exercise control-protection handling.
- Symbols: `ibt_selftest_noendbr` is marked `ANNOTATE_NOENDBR`; `ibt_selftest` loads its address into `%rax` and jumps indirectly.
- Integration role: a targeted low-level test artifact for CET/IBT enforcement paths.
- Study note: the comment notes the `#CP` handler sets `%ax` to 0, implying callers/handlers use register state to verify the expected fault path.

## `sources/bpf-next/arch/x86/kernel/idt.c`
- Purpose: construction and activation of the x86 IDT, including early traps, default traps, APIC/sysvec entries, early handler arrays, and CPU-entry-area remapping.
- Important tables/macros: `early_idts[]`, `def_idts[]`, `ia32_idt[]`, `apic_idts[]`, `idt_table[]`, `idt_descr`, plus descriptor constructors `INTG`, `SYSG`, `ISTG`, `TSKG`.
- Setup stages: `idt_setup_early_handler()` installs generic early fault stubs; `idt_setup_early_traps()` and, on 64-bit, `idt_setup_early_pf()` provide progressively richer trap coverage; `idt_setup_traps()` installs standard exception gates; `idt_setup_apic_and_irq_gates()` fills device/APIC vectors, maps the IDT read-only into the CPU entry area, reloads it, and marks the page RO.
- Integration role: used before and after CPU entry areas/TSS are initialized; 64-bit defers the real #PF handler because early page-table construction still needs the boot-time fault path.
- Security angle: `idt_map_in_cea()` moves the live IDT to a fixed read-only CPU-entry-area alias to avoid address leaks via `sidt` and harden against stray writes.
- Study note: system-vector bookkeeping via `system_vectors` determines both gate installation and visibility in `/proc/interrupts`.

## `sources/bpf-next/arch/x86/kernel/io_delay.c`
- Purpose: runtime selection of legacy I/O delay strategy used by `inb_p`/`outb_p` style delays.
- Important configuration: delay types `0x80`, `0xed`, `udelay`, `none`; compile-time default from `CONFIG_IO_DELAY_*`; runtime override via `early_param("io_delay", ...)`; DMI quirk table that switches certain HP/Quanta systems from `0x80` to `0xed`.
- Core function: `native_io_delay()` emits the selected delay mechanism and is exported for paravirt/native users.
- Integration role: very small arch utility that compensates for hardware where port `0x80` is unsafe or unnecessary.
- Study note: `udelay(2)` is explicitly only an approximation of old bus-based outb delay semantics.

## `sources/bpf-next/arch/x86/kernel/ioport.c`
- Purpose: implementation of x86 `ioperm()` and `iopl()` semantics via per-thread I/O permission bitmaps and TSS bitmap updates.
- Important state: shared `struct io_bitmap` objects with refcount/sequence/max, `thread.io_bitmap`, `thread.iopl_emul`, and global `io_bitmap_sequence`.
- Sharing/update model: `io_bitmap_share()` lets forked tasks share an immutable bitmap copy-on-write style; `ksys_ioperm()` duplicates when refcounted, edits permission bits, updates max used span, and bumps a sequence so return-to-user reload logic updates the TSS bitmap.
- `iopl()` behavior: emulates privilege level 3 as “all ports enabled” without using CPU IOPL, specifically to avoid granting user-space `CLI/STI`; levels 0-2 collapse to disabled access.
- Security/config gating: both syscalls require `CAP_SYS_RAWIO` for privilege gain and respect lockdown; if `CONFIG_X86_IOPL_IOPERM` is off they return `-ENOSYS`.
- Study note: task-local bitmap state and actual TSS state are intentionally decoupled and synchronized lazily on user return.

## `sources/bpf-next/arch/x86/kernel/irq.c`
- Purpose: common x86 IRQ dispatch and statistics code shared by 32-bit and 64-bit, plus APIC/KVM/platform sysvec handlers.
- Important state: per-CPU `irq_stat`, `__softirq_pending`, `hardirq_stack_ptr`, global `irq_err_count`, and per-CPU `vector_irq[]` mapping consumed by dispatch.
- Main dispatch: `common_interrupt` calls `call_irq_handler()`, which looks up `vector_irq[vector]`, reevaluates under `vector_lock` for races with vector setup/teardown, and either handles the IRQ or issues `apic_eoi()` for unused/shutdown vectors.
- Visibility/integration: `arch_show_interrupts()` and `arch_irq_stat_cpu()` export architecture-specific counters to `/proc/interrupts` and `/proc/stat`; many counters are conditional on APIC, SMP, MCE, KVM, Hyper-V, etc.
- Sysvec coverage: includes handlers for platform IPIs, guest-mediated PMIs, KVM posted interrupts/wakeup/nested wakeups, posted MSI notifications, and thermal interrupts.
- Hotplug path: `fixup_irqs()` migrates/retriggers vectors off an offline CPU after a short delay, handling pending IRR state and marking unused vectors.
- Risks/study notes: vector/desc races are explicitly handled; posted MSI notification logic coalesces PIR harvesting to reduce overhead but depends on precise APIC/PI state transitions.

## `sources/bpf-next/arch/x86/kernel/irq_32.c`
- Purpose: 32-bit IRQ-stack management and low-level hardirq/softirq stack switching.
- Important symbols: per-CPU `softirq_stack_ptr`, `irq_init_percpu_irqstack()`, `do_softirq_own_stack()`, `__handle_irq()`, plus optional stack-overflow diagnostics under `CONFIG_DEBUG_STACKOVERFLOW`.
- Stack switching: `execute_on_irq_stack()` avoids nested switching if already on the hardirq stack, stores previous ESP at stack bottom, optionally logs overflow, and invokes `desc->handle_irq` on the hardirq stack.
- Allocation: hardirq and softirq stacks are allocated per CPU from page allocator pages sized by `THREAD_SIZE_ORDER`.
- Integration role: `irq.c` calls `__handle_irq()` on 32-bit only; softirq own-stack support plugs into generic softirq execution.
- Study note: the file assumes thread stacks are power-of-two aligned and uses raw ESP exchanges rather than higher-level helpers.

## `sources/bpf-next/arch/x86/kernel/irq_64.c`
- Purpose: 64-bit per-CPU hardirq stack setup.
- Important state: per-CPU `hardirq_stack_inuse` and page-aligned `irq_stack_backing_store`; `irq_init_percpu_irqstack()` maps or points `hardirq_stack_ptr` at the top of each per-CPU IRQ stack.
- VMAP option: with `CONFIG_VMAP_STACK`, `map_irq_stack()` vmaps the backing pages with guard-page semantics; otherwise it uses the backing store directly.
- Integration role: unlike 32-bit, low-level 64-bit entry code handles stack switching elsewhere; this file is only the allocation/mapping half.
- Study note: storing the top-of-stack pointer pre-adjusted avoids hotpath arithmetic later.

## `sources/bpf-next/arch/x86/kernel/irq_work.c`
- Purpose: x86 APIC-backed delivery for `irq_work`.
- Symbols: `sysvec_irq_work` and `arch_irq_work_raise()`.
- Handler behavior: acknowledges APIC EOI, traces entry/exit, bumps `apic_irq_work_irqs`, and runs `irq_work_run()`.
- Raising path: sends `IRQ_WORK_VECTOR` to self via local APIC if interrupt-based irq_work delivery is available, then waits for ICR idle.
- Integration role: architecture-specific backend used by generic `irq_work` core when local APIC exists.

## `sources/bpf-next/arch/x86/kernel/irqflags.S`
- Purpose: minimal assembly implementation of `native_save_fl()`.
- Behavior: in `.noinstr.text`, executes `pushf`/`pop` into the return register and returns; exported for C users.
- Integration role: low-level helper for reading native interrupt flags without compiler instrumentation noise.
- Study note: placement in `noinstr` is the main detail here.

## `sources/bpf-next/arch/x86/kernel/irqinit.c`
- Purpose: arch IRQ bootstrap, including initial vector-to-IRQ mappings, ISA PIC setup, per-CPU IRQ stack allocation, and final IDT/APIC gate setup.
- Important state/functions: per-CPU `vector_irq` initialized to `VECTOR_UNUSED`, `init_ISA_irqs()`, `init_IRQ()`, and `native_init_IRQ()`.
- Initialization flow: seeds ISA vectors on CPU0, allocates the current CPU IRQ stack, calls platform IRQ init hooks, optionally completes FRED exception setup, installs IDT APIC/IRQ gates when not using FRED, assigns LAPIC system vectors, and requests the cascade IRQ when only legacy PIC routing is present.
- Dependencies/integration: sits between generic x86 init hooks (`x86_init.irqs.*`), `legacy_pic`, IDT setup, LAPIC vector assignment, ACPI/OF IOAPIC discovery, and optional FRED support.
- Study note: this file is the glue that ties legacy PIC assumptions, vector tables, and modern APIC/FRED entry machinery into one boot-time sequence.
