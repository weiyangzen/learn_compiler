## `sources/bpf-next/arch/powerpc/kernel/interrupt.c`
Purpose: C-side interrupt/syscall exit preparation for PowerPC, covering user and kernel return paths, restart handling, KUAP restore, TM/FPU restore, and soft-mask retry logic.

Important symbols/configuration: `prep_irq_for_enabled_exit()` coordinates tracing and hard-disable policy via `interrupt_exit_not_reentrant`; `interrupt_exit_user_prepare_main()` drains `_TIF_*` work, restores math/TM state, validates SRR state, restores KUAP, and updates accounting; `syscall_exit_prepare()` converts syscall return/error conventions and handles `_TIF_PERSYSCALL_MASK` / tracing; `interrupt_exit_kernel_prepare()` handles preemption, soft-pending replay, and `_TIF_EMULATE_STACK_STORE`. `CONFIG_PPC64`, `CONFIG_PPC_BOOK3S_64`, `CONFIG_PPC_TRANSACTIONAL_MEM`, `CONFIG_PPC_FPU`, `CONFIG_PREEMPT_DYNAMIC`, and KUAP-related config materially change behavior.

Dependencies/integration: tightly coupled to low-level assembly return stubs in `interrupt_64.S`, PACA state (`irq_happened`, SRR-valid flags, `tm_scratch`), thread flags, context tracking, tracing, scheduler entry points, and math/TM restore helpers.

Risks: correctness depends on subtle ordering of `trace_hardirqs_*`, MSR EE/RI manipulation, PACA pending bits, and SRR validity races with NMIs; retry paths (`goto again`) intentionally re-run exit preparation when lazy interrupts appear; stack-store emulation is explicitly non-restartable.

Study notes: track the user path first (`syscall_exit_prepare()` -> `interrupt_exit_user_prepare_main()`), then kernel return/restart variants; `check_return_regs_valid()` is a debug integrity check plus fixup for clobbered SRRs, not normal control flow.

## `sources/bpf-next/arch/powerpc/kernel/interrupt_64.S`
Purpose: 64-bit assembly entry/exit machinery for syscalls and interrupt returns, including SCV/sc paths, restart sections for soft-masked interrupts, and fast return paths.

Important symbols/configuration: `system_call_vectored` macro builds SCV syscall entry/exit variants; `system_call_common[_real]` handles classic syscall entry; `interrupt_return_macro` emits `interrupt_return_srr` and `interrupt_return_hsrr`; restart points are annotated with `SOFT_MASK_TABLE` and `RESTART_TABLE`; `DEBUG_SRR_VALID` optionally checks hardware SRRs against saved frame state. `CONFIG_PPC_BOOK3S`, `CONFIG_INTERRUPT_SANITIZE_REGISTERS`, `CONFIG_PPC_IRQ_SOFT_MASK_DEBUG`, and CPU feature fixups alter emitted paths.

Dependencies/integration: calls C helpers such as `system_call_exception`, `syscall_exit_prepare`, `interrupt_exit_user_prepare`, `interrupt_exit_kernel_prepare`, and restart helpers from `interrupt.c`; relies on PACA fields like `PACAIRQHAPPENED`, `PACAIRQSOFTMASK`, `PACA_EXIT_SAVE_R1`, and SRR-valid bytes.

Risks: restart correctness depends on assembly atomicity around PACA soft-mask/hard-disable state; user/kernel exit paths differ subtly in register restore policy and whether full GPR restore is required; SRR-valid clearing before `_MSR` mutation prevents stale debug warnings and wrong returns.

Study notes: read one path end-to-end first (`system_call_common` entry to `.Lsyscall_exit`), then compare with SCV and interrupt return macros; the restart sections are central to how soft-masked pending interrupts are made safe without losing return context.

## `sources/bpf-next/arch/powerpc/kernel/io.c`
Purpose: generic PowerPC I/O string and memory-copy primitives for MMIO/PIO-style regions, implemented in C with explicit ordering barriers.

Important symbols/configuration: `_insb/_insw/_insl` and `_outsb/_outsw/_outsl` implement repeated port reads/writes; `_memset_io`, `_memcpy_fromio`, and `_memcpy_toio` do aligned 4-byte bulk transfers with byte fallbacks; `isa_io_special` is declared here but defined by platform setup. The code uses `mb()`, `eieio()`, and `data_barrier()` to enforce device ordering.

Dependencies/integration: exported for drivers and arch I/O helpers through `<asm/io.h>`; depends on compiler type annotations like `__iomem`/`__force` and platform barrier semantics.

Risks: assumes simple width-preserving device accesses and uses direct volatile dereference; alignment is optimized but not endian-converting; misuse on non-cache-coherent or special bus windows would be outside what this file handles.

Study notes: the important thing is the barrier pattern, not the loops themselves; compare read-side `eieio()`/`data_barrier()` usage with write-side `mb()` fences.

## `sources/bpf-next/arch/powerpc/kernel/iomap.c`
Purpose: minimal architecture `iomap` support, mainly mapping I/O ports into the PowerPC virtual I/O base and unmapping PCI I/O mappings safely.

Important symbols/configuration: `ioport_map()` returns `port + _IO_BASE`; `pci_iounmap()` is PCI-only and skips `iounmap()` for addresses recognized as ISA or PCI I/O-port virtual aliases.

Dependencies/integration: depends on `_IO_BASE`, `isa_vaddr_is_ioport()`, `pcibios_vaddr_is_ioport()`, and generic `iounmap()`; used by generic PCI/iomap consumers.

Risks: intentionally trivial; correctness hinges on helper predicates correctly distinguishing true MMIO mappings from virtualized I/O-port addresses.

Study notes: this file is mostly glue, useful mainly for understanding how PowerPC represents port I/O in the kernel virtual address space.

## `sources/bpf-next/arch/powerpc/kernel/iommu.c`
Purpose: core PowerPC IOMMU/TCE table management for DMA mapping, scatter-gather merging, coherent allocation, debug/fault-injection hooks, and optional Linux IOMMU API integration.

Important symbols/configuration: `iommu_range_alloc()` allocates bitmap-backed TCE slots across per-pool/large-pool regions with mask/alignment handling; `iommu_alloc()` programs hardware through `tbl->it_ops->set`; `ppc_iommu_map_sg()` merges SG entries unless `novmerge`; `iommu_init_table()` builds bitmap/pool state and reserves top quarter for large allocs. Boot params `iommu=novmerge|vmerge` and `fail_iommu=` affect behavior; `CONFIG_FAIL_IOMMU`, `CONFIG_IOMMU_DEBUGFS`, `CONFIG_IOMMU_API`, and platform configs add large subsystems.

Dependencies/integration: depends on `struct iommu_table`, `it_ops` callbacks (`set/clear/flush/get/xchg_no_kill/free`), DMA API helpers, scatterlist APIs, kref lifetime, PCI/VIO buses, and optional SPAPR IOMMU domain/group plumbing.

Risks: pool-hint allocator is concurrency-sensitive and bitmap corruption would be catastrophic; SG failure unwind uses partially built DMA segments and must stay aligned with merge logic; crash-dump/fadump table preservation has special semantics and reserved ranges matter for correctness.

Study notes: separate the file into four concerns: allocation bitmap logic, DMA map/unmap front-ends, table lifetime/reservation, and `CONFIG_IOMMU_API` registration; the `it_ops` contract is the real hardware boundary.

## `sources/bpf-next/arch/powerpc/kernel/irq.c`
Purpose: generic arch IRQ support shared across PPC variants: per-CPU stats exposure, hardirq/softirq stack switching, top-level IRQ dispatch, and CPU selection for IRQ affinity.

Important symbols/configuration: `arch_show_interrupts()` and `arch_irq_stat_cpu()` format `/proc/interrupts` and `/proc/stat` data; `__do_irq()` fetches IRQ via static call `ppc_get_irq`, optionally re-enables hard IRQs, and dispatches with `generic_handle_irq`; `__do_IRQ()` switches to `hardirq_ctx`; `init_IRQ()` wires platform callbacks and optional vmapped IRQ stacks. `CONFIG_SOFTIRQ_ON_OWN_STACK`, `CONFIG_VMAP_STACK`, `CONFIG_SMP`, and feature flags for HMI/doorbell/watchdog alter behavior.

Dependencies/integration: uses `ppc_md.get_irq/init_IRQ`, tracing hooks, `irq_stat`, per-CPU stack arrays, and assembly entry `DEFINE_INTERRUPT_HANDLER_ASYNC(do_IRQ)`.

Risks: stack-switch inline asm must preserve ABI/clobbers exactly; incorrect `ppc_get_irq` wiring breaks all interrupt delivery; duplicate `"LOC"` labels in `arch_show_interrupts()` represent two different timer counters and may be easy to misread.

Study notes: the static-call indirection is the platform hook worth remembering; read `__do_IRQ()` only after understanding how per-CPU hardirq stacks are provisioned.

## `sources/bpf-next/arch/powerpc/kernel/irq_64.c`
Purpose: 64-bit soft-mask interrupt state management, replay of deferred interrupts, idle-entry preparation, and Book3S wakeup reason decoding.

Important symbols/configuration: `__replay_soft_interrupts()` synthesizes `pt_regs` and replays HMI/DEC/EE/doorbell/PMI in priority order; `arch_local_irq_restore()` is the central soft-mask restore/replay state machine using PACA restart-safe transitions; `prep_irq_for_idle()` and `prep_irq_for_idle_irqsoff()` sanitize pending state before idle; `irq_set_pending_from_srr1()` maps Book3S idle wake reasons to PACA bits. `CONFIG_PPC_BOOK3S`, `CONFIG_PPC_KUAP`, `CONFIG_PPC_IRQ_SOFT_MASK_DEBUG`, and `CONFIG_PPC_DOORBELL` matter heavily.

Dependencies/integration: relies on PACA fields (`irq_happened`, `irq_soft_mask`, KUAP state), low-level helpers like `__hard_irq_disable/enable`, replay consumers (`do_IRQ`, `timer_interrupt`, `performance_monitor_exception`, etc.), and restart-table-aware assembly return code in `interrupt_64.S`.

Risks: this file encodes the nontrivial invariant that pending soft-masked interrupts must not be lost or overtaken by newly arriving ones; replay can recurse via softirq processing, so preempt/irq_enter/irq_exit ordering is deliberate; KUAP save/restore around replay is a correctness guard for unexpected callers.

Study notes: `arch_local_irq_restore()` is the key routine; understand the distinct cases for simple enable, hard-disabled pending-only, and full replay-required paths.

## `sources/bpf-next/arch/powerpc/kernel/isa-bridge.c`
Purpose: discover, map, and track a legacy ISA bridge from device tree and PCI notifications, establishing the global ISA I/O window.

Important symbols/configuration: `isa_bridge_find_early()` and `isa_bridge_init_non_pci()` perform early OF-based discovery; `process_ISA_OF_ranges()` parses `ranges` and remaps up to 64 KiB of ISA I/O space; `isa_bridge_notify()` updates cached bridge state on PCI add/remove. Global state includes `isa_io_base`, `isa_bridge_devnode`, and exported `isa_bridge_pcidev`.

Dependencies/integration: uses OF range parsing/translation, early or normal mapping helpers (`early_ioremap_range`, `vmap_page_range`, `vunmap_range`), PCI bus notifier registration, and host bridge `io_base_phys`.

Risks: removal path sets `isa_io_base = ISA_IO_BASE` rather than clearing it to zero despite the comment saying otherwise, which is worth scrutinizing; bridge range handling rejects unaligned mappings and falls back to 64 KiB defaults when only PHB base is known.

Study notes: this is platform-plumbing code; the important flow is early OF discovery before PCI is fully enumerated, then notifier-based attachment of the matching PCI device later.

## `sources/bpf-next/arch/powerpc/kernel/jump_label.c`
Purpose: PowerPC backend for static key / jump label patching.

Important symbols/configuration: `arch_jump_label_transform()` either patches a branch to `jump_entry_target(entry)` or writes a PPC NOP via `patch_instruction()` and `ppc_inst(PPC_RAW_NOP())`.

Dependencies/integration: depends on generic jump label metadata plus arch text patching helpers from `asm/text-patching.h`.

Risks: minimal here; correctness is delegated to branch/instruction patching primitives and their synchronization guarantees.

Study notes: tiny file, but it shows PowerPC static keys are implemented as a literal branch-vs-NOP rewrite.

## `sources/bpf-next/arch/powerpc/kernel/kdebugfs.c`
Purpose: create and export the top-level `debugfs` directory for PowerPC arch-specific debug entries.

Important symbols/configuration: `arch_debugfs_dir` is exported; `arch_kdebugfs_init()` creates `debugfs_create_dir("powerpc", NULL)` at `arch_initcall` time.

Dependencies/integration: other arch code can hang debugfs files under `arch_debugfs_dir`.

Risks: no error handling beyond storing the returned dentry; consumers must tolerate a NULL/error-like debugfs state per generic debugfs conventions.

Study notes: purely infrastructure.

## `sources/bpf-next/arch/powerpc/kernel/kgdb.c`
Purpose: PowerPC KGDB backend: trap-to-signal mapping, register marshaling for GDB, breakpoint patching, and debugger hook installation.

Important symbols/configuration: `hard_trap_info[]` maps PowerPC trap vectors to GDB signal numbers; `sleeping_thread_to_gdb_regs()`, `dbg_get_reg()`, and `dbg_set_reg()` translate between `pt_regs`/thread state and GDB register layout; `kgdb_arch_handle_exception()` handles `s`/`c` packets and sets MSR single-step state (`MSR_DE`/`MSR_SE`); `kgdb_arch_set_breakpoint()` / `kgdb_arch_remove_breakpoint()` use instruction patching with `BREAK_INSTR`.

Dependencies/integration: depends on generic KGDB core, PowerPC debug hooks like `__debugger*`, `pt_regs`, optional SPE state on 85xx, and text patching helpers.

Risks: debugger hook installation swaps global handler pointers, so partial init/exit failures would be sensitive; register layout is ABI- and config-dependent; breakpoint handling intentionally ignores user-mode hits.

Study notes: trap mapping and reg packing are the most reusable parts; the hook replacement in `kgdb_arch_init()` shows where KGDB intercepts existing PowerPC debug entry points.

## `sources/bpf-next/arch/powerpc/kernel/kprobes-ftrace.c`
Purpose: optimized kprobe hit handling when a probe can ride on ftrace instead of a trap breakpoint.

Important symbols/configuration: `kprobe_ftrace_handler()` acquires ftrace recursion protection, resolves the probe at `nip`, adjusts PowerPC `NIP` backward by `MCOUNT_INSN_SIZE` for pre-handler semantics, then emulates completion and optional post-handler invocation; `arch_prepare_kprobe_ftrace()` marks the probe as having no copied instruction slot.

Dependencies/integration: depends on ftrace callbacks/regs, generic kprobe state (`current_kprobe`, `kprobe_ctlblk`), and PowerPC calling convention for ftrace sites.

Risks: recursion handling and `NIP` adjustment are architecture-specific; unlike trap-based probes there is no instruction copy, so semantics rely on the ftrace interception point matching the expected function entry location.

Study notes: compare with `kprobes.c` to see the optimized path avoiding breakpoint/single-step machinery.

## `sources/bpf-next/arch/powerpc/kernel/kprobes.c`
Purpose: primary PowerPC kprobes implementation, including probe placement validation, copied-instruction execution, emulation/single-step flow, and fault handling.

Important symbols/configuration: `arch_prepare_kprobe()` validates alignment, prefixed-instruction boundaries, and single-step support before allocating an instruction slot; `kprobe_lookup_name()` is ABI-aware for PPC64 ABIv1/ABIv2 and ftrace locations; `kprobe_handler()` manages first-hit vs reentry behavior, tries `emulate_step()`, otherwise sets up single-step; `kprobe_post_handler()` and `kprobe_fault_handler()` restore state and integrate with exception tables.

Dependencies/integration: depends on text patching, instruction decode/emulation (`ppc_inst_*`, `emulate_step`, `can_single_step`), per-CPU current probe state, kallsyms/ftrace, and generic kprobe APIs.

Risks: prefixed instruction handling is critical on newer PPC; mixed ftrace-backed and trap-backed probes complicate previous-instruction checks; reentry paths intentionally suppress user handlers and only preserve probe machinery.

Study notes: understand three execution modes: direct emulation, copied-instruction single-step, and ftrace-backed entry probing; the ABI-specific symbol resolution logic matters for PPC64 module/function symbols.

## `sources/bpf-next/arch/powerpc/kernel/kvm.c`
Purpose: paravirtualized guest-side live patching for KVM on PowerPC using the “magic page,” replacing selected privileged register accesses and control instructions with guest-friendly sequences.

Important symbols/configuration: `kvm_use_magic_page()` maps the shared page via `epapr_hypercall`, scans kernel text, and rewrites matched instructions through `kvm_check_ins()`; multiple `kvm_patch_ins_*()` helpers replace MFSPR/MTSPR, `mtmsr[d]`, `wrtee[i]`, `mtsrin`, `tlbsync`, etc.; scratch code is allocated from `kvm_tmp` and patched with branch offsets into `kvm_emul.S` templates. Enabled only if `kvm_para_available()`, `epapr_paravirt_enabled`, and `KVM_FEATURE_MAGIC_PAGE` are present.

Dependencies/integration: depends on KVM paravirt shared struct layout (`struct kvm_vcpu_arch_shared`), ePAPR hypercalls, text section bounds (`_stext/_etext`), cache flush, and template blobs exported by `kvm_emul.S`.

Risks: runtime text scanning/patching is architecture- and relocation-sensitive; some relocatable Book3S cases deliberately skip branch patching in interrupt handlers; `kvm_patching_worked` is best-effort, so partial optimization failure must still leave a functional kernel.

Study notes: this file is easier to read if split into patch emitters, template allocator/branch wiring, instruction classifier, then init path; the magic-page offsets are the ABI surface with the hypervisor.

## `sources/bpf-next/arch/powerpc/kernel/kvm_emul.S`
Purpose: assembly template bodies used by `kvm.c` to emulate sensitive instructions through the KVM magic page without exiting to the hypervisor in common cases.

Important symbols/configuration: templates include `kvm_emulate_mtmsrd`, `kvm_emulate_mtmsr`, `kvm_emulate_wrtee`, `kvm_emulate_wrteei_0`, and `kvm_emulate_mtsrin`; each exports branch/register/original-instruction offset metadata and template length; `SCRATCH_SAVE` / `SCRATCH_RESTORE` use magic-page scratch slots and a “critical” marker to protect the sequence.

Dependencies/integration: consumed directly by `kvm.c`, which copies these bodies into `kvm_tmp`, patches register loads/original opcodes/return branches, and then rewrites kernel instructions to branch into them.

Risks: templates assume exact shared-page layout and scratch semantics; they rely on the host observing `KVM_MAGIC_INT` and guest-updated `MSR` shadow values correctly; any mismatch between exported offsets and `kvm.c` expectations would silently corrupt generated code.

Study notes: read one template with its paired C patcher, e.g. `kvm_emulate_mtmsr` with `kvm_patch_ins_mtmsr()`, to see how the offset constants are consumed.

## `sources/bpf-next/arch/powerpc/kernel/l2cr_6xx.S`
Purpose: low-level cache-control routines for classic 6xx/7xx/74xx-era CPUs, including safe enable/disable/invalidate sequences for L2/L3 and L1 flush/invalidate helpers.

Important symbols/configuration: `_set_L2CR` flushes old contents if enabled, globally invalidates, then optionally re-enables L2 with errata workarounds; `_set_L3CR` does analogous work for 745x L3; `__flush_disable_L1` and `__inval_enable_L1` manage L1 caches. CPU feature fixup sections gate availability and model-specific behavior such as 7450 prefetch quirks.

Dependencies/integration: uses SPR accesses (`L2CR`, `L3CR`, `HID0`, `MSSCR0`), feature-fixup macros, and real-mode/interrupt masking assumptions from early platform code.

Risks: highly hardware-specific and sensitive to errata; comments explicitly call out assumptions about cache sizes, invalidation semantics, and DPM/prefetch bugs; these routines disable interrupts and manipulate relocation state indirectly through cache-affecting operations.

Study notes: treat this as archival/platform bring-up code for older CPUs; the comments are part of the spec here and explain why the order is so rigid.

## `sources/bpf-next/arch/powerpc/kernel/legacy_serial.c`
Purpose: early discovery and registration of legacy 8250-compatible serial ports from device tree across SoC, ISA/LPC, and PCI paths, including boot-console setup.

Important symbols/configuration: `find_legacy_serial_ports()` builds `legacy_serial_ports[]` / `legacy_serial_infos[]` and tracks `legacy_serial_console`; `add_legacy_*_port()` variants parse OF properties like `clock-frequency`, `current-speed`, `reg-shift`, translated addresses, and IRQ parent quirks; `setup_legacy_serial_console()` initializes `udbg` via early ioremap or PIO; `serial_dev_init()` later fixes IRQs/PIO/MMIO mappings and registers a `serial8250` platform device. `CONFIG_PCI` and `CONFIG_SERIAL_8250_CONSOLE` materially expand behavior.

Dependencies/integration: depends on OF traversal/translation, PCI hose helpers, early/normal ioremap, `udbg_uart_*`, `serial8250` platform data, and OF-chosen stdout properties.

Risks: this file mixes very early boot assumptions with later device registration; untranslated PIO and TSI-specific accessors are platform quirks; index assignment/replacement logic can reshuffle earlier entries when location hints collide.

Study notes: separate early-console support from later serial8250 platform registration; the various `add_legacy_*` paths encode board-discovery policy more than UART logic.

## `sources/bpf-next/arch/powerpc/kernel/mce.c`
Purpose: common machine-check event recording, notifier dispatch, deferred processing, and formatted reporting.

Important symbols/configuration: `save_mce_event()` records per-CPU nested MCE data in `local_paca->mce_info`; `get_mce_event()` / `release_mce_event()` expose the current event; `machine_check_queue_event()` and UE-specific queueing defer work until safer contexts; `mce_run_irq_context_handlers()` drains queued logging and schedules UE processing; `machine_check_print_event_info()` renders typed events. `MAX_MC_EVT`, `CONFIG_MEMORY_FAILURE`, and notifier registration shape behavior.

Dependencies/integration: relies on PACA-resident `mce_info`, irq-work raising, blocking notifier chains, memory failure handling, and platform hooks like `ppc_md.machine_check_log_err`.

Risks: nested-event counters can exceed buffer capacity intentionally, after which events are silently dropped; deferred UE handling distinguishes “ignore_event” fixup cases from true memory failure escalation; printing and queue draining run outside the real-mode early handler by design.

Study notes: the real-time path is “decode elsewhere, record here”; study queue semantics separately for unrecoverable generic events vs UE events with physical-address follow-up.

## `sources/bpf-next/arch/powerpc/kernel/mce_power.c`
Purpose: POWER7/8/9/10-specific early machine-check decoding and limited recovery for instruction/data-side errors.

Important symbols/configuration: per-generation `mce_ierror_table[]` and `mce_derror_table[]` map SRR1/DSISR patterns to typed `mce_error_info`; `mce_handle_ierror()` / `mce_handle_derror()` optionally flush SLB/ERAT/TLB state, capture fault addresses, and classify severity/initiator; `mce_handle_ue_error()` attempts recovery through exception-table fixups or platform-specific recovery; entry points `__machine_check_early_realmode_p7/p8/p9/p10()` apply generation-specific quirks before calling common decode.

Dependencies/integration: depends on `mce.c` for event saving, low-level MMU helpers (`__find_linux_pte`, SLB/TLB/ERAT flushes), instruction analysis for deriving load/store EA, PACA nesting state, and optional KVM guest detection.

Risks: runs in early real mode and may race page-table state while translating addresses; several P9/P10 cases need explicit SRR1 reinterpretation because store-related async errors are encoded oddly; recovery is intentionally conservative in guest context.

Study notes: the decode tables are the main content; read them as the hardware contract, then see how the handlers translate table rows into recorded events and attempted recovery.

## `sources/bpf-next/arch/powerpc/kernel/misc.S`
Purpose: small low-level assembly helpers shared across PPC32/64, including relocation offset discovery, `setjmp`/`longjmp`, and current stack-frame retrieval.

Important symbols/configuration: `reloc_offset` / `add_reloc_offset` compute runtime-vs-link-time delta before full mapping; `setjmp` and `longjmp` save/restore LR, SP, TOC, CR, and nonvolatile GPRs with PPC32/PPC64 differences; `current_stack_frame` exports the caller’s frame pointer slot.

Dependencies/integration: depends on ABI-specific register-save conventions and assembler macros like `PPC_STL/PPC_LL`.

Risks: these routines are ABI-sensitive and intentionally minimal; incorrect save layout would corrupt control flow globally.

Study notes: useful mostly for early boot relocation and nonlocal jump implementation details.

## `sources/bpf-next/arch/powerpc/kernel/misc_32.S`
Purpose: 32-bit PowerPC assembly miscellany: GOT relocation, CPU setup callback trampoline, old cpufreq helpers, page copy, arithmetic helpers, and SMP secondary resume.

Important symbols/configuration: `reloc_got2` adjusts `.got2` during relocation; `call_setup_cpu` invokes `cur_cpu_spec->setup`; `copy_page` is an optimized cache-aware page copy using `dcbt/dcbz`; `__ashrdi3/__ashldi3/__lshrdi3`, `__cmpdi2/__ucmpdi2`, and `__bswapdi2` provide compiler runtime support; optional PMac cpufreq helpers manipulate HID registers.

Dependencies/integration: used by early boot, compiler-generated runtime calls, and some platform power-management code; relies heavily on cache geometry macros and CPU feature fixups.

Risks: `copy_page` assumes cacheable aligned destinations and exact cache-line constants; cpufreq helpers directly touch HID/nap-save state; these are foundational assembly utilities, so ABI or cache-geometry mistakes would be broad-impact.

Study notes: most of the file is runtime support rather than kernel policy; `copy_page` and relocation helpers are the highest-signal pieces.

## `sources/bpf-next/arch/powerpc/kernel/misc_64.S`
Purpose: 64-bit assembly miscellany: byte-swap helper, a set of real-mode device access helpers, PMac/PA Semi/SCOM routines, and kexec transition code.

Important symbols/configuration: `__bswapdi2` provides compiler runtime support; `real_readb`/`real_writeb` and PASemi variants perform MMU-off device accesses; `scom970_read/write` issue SCOM transactions on PMac64; `kexec_wait`, `kexec_smp_wait`, `real_mode`, and `kexec_sequence` orchestrate secondary CPU parking, MMU-off transition, low-memory copy, and jump into the new kernel. `CONFIG_KEXEC_CORE`, `CONFIG_PPC_BOOK3E_64`, and platform configs enable large chunks.

Dependencies/integration: interacts with PACA state, low-level MSR/SRR manipulation, kexec copy helpers, and platform-specific hardware SPRs.

Risks: kexec paths are terminal, real-mode, and architecture-specific; Book3E needs a temporary identity TLB; the helpers assume interrupts are already controlled and that copied low-memory stubs are valid for the next kernel.

Study notes: split the file mentally into runtime helper fragments and the kexec handoff path; `real_mode` is the bridge between them.

## `sources/bpf-next/arch/powerpc/kernel/module.c`
Purpose: PowerPC module finalization hook, applying post-load feature/text fixups and recording ABI-specific metadata.

Important symbols/configuration: `find_section()` locates ELF sections by name; `module_finalize()` runs `module_finalize_ftrace()`, applies CPU/MMU/firmware/spec-barrier/lwsync fixups over special sections, and records `.opd` bounds for PPC64 ELFv1.

Dependencies/integration: depends on module loader ELF metadata, platform fixup helpers (`do_feature_fixups`, `do_barrier_nospec_fixups_range`, `do_lwsync_fixups`), CPU spec globals, and ftrace finalization.

Risks: module correctness depends on these fixup sections matching what the compiler/assembler emitted; missing or malformed sections would leave instruction sequences unadapted to the current CPU/MMU/firmware environment.

Study notes: this is the module-time analogue of early boot feature fixups; `.opd` handling matters only for PPC64 ABIv1 function descriptor modules.
