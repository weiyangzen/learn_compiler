## `sources/bpf-next/arch/alpha/include/asm/core_marvel.h`
Purpose: EV7/Marvel IO7 chipset register map and Alpha I/O access glue. Key symbols: `MARVEL_MAX_PIDS`, `MARVEL_NR_IRQS`, `ev7_csrs`, `io7_ioport_csrs`, `io7_port7_csrs`, `IO7_*` address macros, `struct io7{,_port}`. Depends on `asm/compiler.h`, `asm/io_trivial.h`, and external `marvel_ioread8/iowrite8/ioremap`; role is a machine-specific backend for `asm/io.h`. Risks/study: address derivation is bit-encoded and fragile, unions use implementation-defined bitfields, and `marvel_is_ioaddr()`/`marvel_is_mmio()` rely on chipset-specific address tagging.

## `sources/bpf-next/arch/alpha/include/asm/core_mcpcia.h`
Purpose: RAWHIDE/MCPCIA sparse-space PCI core logic definitions plus inline accessors. Key symbols: `MCPCIA_*` space/CSR macros, `MCPCIA_ONE_HAE_WINDOW`, `MCPCIA_FROB_MMIO`, `__mcpcia_is_mmio()`, `mcpcia_ioread*`/`iowrite*`. Depends on `asm/mce.h`, `asm/io.h`-level `set_hae()`, and `asm/io_trivial.h`; role is translating Alpha virtual addresses to MCPCIA sparse/dense bus cycles. Risks/study: HAE-window configuration changes semantics, 8/16-bit ops are sparse-only and endian/shift sensitive, and the MMIO test (`addr & 0x80000000UL`) is a chipset convention.

## `sources/bpf-next/arch/alpha/include/asm/core_polaris.h`
Purpose: POLARIS controller address map and dense/BWX-only I/O backend for 21164PC systems. Key symbols: `POLARIS_*_BASE`, config-register aliases like `POLARIS_W_CMD`, `struct el_POLARIS_sysdata_mcheck`, `polaris_ioportmap/ioremap`. Depends on `asm/io_trivial.h`; role is a very simple dense-space implementation used by generic Alpha I/O wrappers. Risks/study: comments explicitly say only BWX/dense is supported, so sparse paths or non-BWX assumptions are intentionally absent.

## `sources/bpf-next/arch/alpha/include/asm/core_t2.h`
Purpose: T2/SABLE core-logic register map, machine-check frame layouts, and sparse I/O/MMIO accessors. Key symbols: `T2_*` address/CSR macros, many `el_t2_*` logout structs, `t2_read*`/`write*`, `IOPORT` macro-generated `t2_ioread*`/`iowrite*`. Depends on `asm/io.h` HAE helpers, `asm/io_trivial.h`, and Alpha barrier/compiler intrinsics. Risks/study: even 32-bit MMIO uses sparse space, `T2_ONE_HAE_WINDOW` changes address handling, and the error-frame structs are ABI-like and layout sensitive.

## `sources/bpf-next/arch/alpha/include/asm/core_titan.h`
Purpose: TITAN/Privateer chipset register definitions, error-bit unions, and linear-space I/O hookup. Key symbols: `titan_cchip/dchip/pachip`, `TITAN_*` base macros, `TPAchipWSBA/PCTL/SERR/PERR/AGPERR`, `TITAN_agp`, `TITAN_bootcpu`. Depends on `asm/io_trivial.h` plus external `titan_ioportmap/ioremap/iounmap/is_mmio`; role is exposing chipset CSR layout while leaving most access policy to out-of-line code. Risks/study: many unions encode hardware bitfields directly, hose numbering folds PCI and AGP ports together, and `TITAN_DAC_OFFSET` is marked as an unconfirmed guess.

## `sources/bpf-next/arch/alpha/include/asm/core_tsunami.h`
Purpose: TSUNAMI/TYPHOON chipset register map and linear PCI memory/I/O definitions. Key symbols: `tsunami_cchip/dchip/pchip`, `TPchipPERROR/WSBA/PCTL/PERRMASK`, `TSUNAMI_*` hose/space macros, `TSUNAMI_bootcpu`. Depends on `asm/io_trivial.h` and external `tsunami_ioportmap/ioremap`; role is the EV6-class machine backend for `asm/io.h`. Risks/study: `tsunami_is_mmio()` is a pure address-bit heuristic, and hardware error unions are tightly coupled to spec bit positions.

## `sources/bpf-next/arch/alpha/include/asm/core_wildfire.h`
Purpose: Wildfire multi-QBB topology/register definitions and linear-space I/O mapping. Key symbols: `WILDFIRE_MAX_QBB`, IRQ geometry macros, QBB existence masks, many CSR structs (`wildfire_qsd/qsa/iop/gp/pca/pci`), and `WILDFIRE_*` entity/address macros. Depends on `asm/io_trivial.h`; role is describing Wildfire’s distributed hardware topology so generic code can compute per-QBB/per-hose register addresses. Risks/study: address formation composes inverted QBB bits plus entity selectors, making mistakes easy; many structs are partial (“not complete”).

## `sources/bpf-next/arch/alpha/include/asm/delay.h`
Purpose: declares busy-wait delay primitives. Key symbols: `__delay`, `udelay`, `ndelay`. Depends on out-of-line implementations; role is the arch contract used by generic timing code. Risks/study: no inline calibration detail is visible here.

## `sources/bpf-next/arch/alpha/include/asm/device.h`
Purpose: no Alpha-specific device extension, just re-export generic device definitions. Key symbols: none beyond include. Depends on `asm-generic/device.h`; role is compatibility surface for include paths. Risks/study: effectively a placeholder.

## `sources/bpf-next/arch/alpha/include/asm/dma-mapping.h`
Purpose: selects Alpha’s DMA mapping ops. Key symbols: external `alpha_pci_ops`, `get_arch_dma_ops()`. Depends on `struct dma_map_ops`; role is a tiny arch hook into generic DMA APIs. Risks/study: all behavior lives in the referenced ops table, not here.

## `sources/bpf-next/arch/alpha/include/asm/dma.h`
Purpose: ISA-compatible DMA controller programming for Alpha, including platform DMA address limits. Key symbols: channel/page register constants, `MAX_ISA_DMA_ADDRESS` selection, `claim_dma_lock()`, `enable_dma()`, `set_dma_addr()`, `set_dma_count()`, `get_dma_residue()`. Depends on `asm/io.h` port I/O and `alpha_mv` for generic kernels; role is low-level 8237-style DMA setup for legacy devices. Risks/study: upper-address limits vary by platform, channel 5-7 semantics are word-based, and register ordering matters (`set_dma_page()` writes hipage last to enable 32-bit mode).

## `sources/bpf-next/arch/alpha/include/asm/elf.h`
Purpose: Alpha ELF ABI constants, relocation IDs, core-dump register layout, and auxvec population hooks. Key symbols: `R_ALPHA_*`, `ELF_NGREG`, `elf_check_arch()`, `ELF_PLATFORM`, `ARCH_DLINFO`. Depends on `asm/auxvec.h`, `asm/special_insns.h`, and external dump/cache-shape globals; role is the arch ELF contract for loader, core dump, and user ABI. Risks/study: `ELF_PLATFORM` derives CPU flavor from runtime instructions, and auxvec size must track `ARCH_DLINFO`.

## `sources/bpf-next/arch/alpha/include/asm/emergency-restart.h`
Purpose: uses generic emergency restart support. Key symbols: none local. Depends on `asm-generic/emergency-restart.h`; role is a thin arch wrapper. Risks/study: platform-specific restart path is elsewhere.

## `sources/bpf-next/arch/alpha/include/asm/err_common.h`
Purpose: common Alpha machine-check/error-log packet classes, SCB vectors, and generic subpacket header format. Key symbols: `SCB_Q_*`, `MCHK_DISPOSITION_*`, `EL_CLASS__*`, `union el_timestamp`, `struct el_subpacket`. Depends on basic integer types; role is the shared schema for parsers of firmware/PAL error logs. Risks/study: these are binary layout definitions; type/class constants are part of a de facto on-wire/on-log ABI.

## `sources/bpf-next/arch/alpha/include/asm/err_ev6.h`
Purpose: placeholder include for EV6 error handling. Key symbols: none. Depends on nothing else here; role is keeping include structure stable. Risks/study: actual EV6-specific log schemas are absent from this subset.

## `sources/bpf-next/arch/alpha/include/asm/err_ev7.h`
Purpose: EV7 PAL logout/environmental subpacket schemas and collection helpers. Key symbols: `ev7_pal_*_subpacket` structs, `ev7_lf_env_index()`, `ev7_lf_subpackets`. Depends on `el_timestamp`, `EL_TYPE__PAL__*` constants, and `BUG_ON`; role is decoding EV7 error-log subpackets into typed views. Risks/study: `ev7_lf_env_index()` enforces type-range assumptions at runtime, and structure layouts must match firmware records exactly.

## `sources/bpf-next/arch/alpha/include/asm/extable.h`
Purpose: defines Alpha exception-table entry encoding and fixup logic. Key symbols: `struct exception_table_entry`, `fixup_exception()`, `swap_ex_entry_fixup()`, `ARCH_HAS_RELATIVE_EXTABLE`. Depends on Alpha load/fixup encoding conventions; role is enabling fault-tolerant user accesses and LL/SC retry paths. Risks/study: `fixup` is deliberately arranged like a MEM-format instruction, so layout changes would break assembly-side producers.

## `sources/bpf-next/arch/alpha/include/asm/floppy.h`
Purpose: Alpha-specific floppy driver hooks, mostly ISA DMA/IRQ wrappers with optional PCI DMA mapping. Key symbols: `fd_*` macros, `alpha_fd_dma_setup()`, `FDC1/FDC2`, `FLOPPY0_TYPE`. Depends on DMA APIs, `isa_bridge`, and legacy IRQ/DMA helpers; role is adapting generic floppy code to Alpha bus/DMA quirks. Risks/study: `alpha_fd_dma_setup()` caches the previous DMA mapping and reuses/unmaps it based on `(addr,size,dir)` identity.

## `sources/bpf-next/arch/alpha/include/asm/fpu.h`
Purpose: FPCR accessors and software-status synchronization helpers. Key symbols: `rdfpcr()`, `wrfpcr()`, `swcr_update_status()`, external FP register read/write helpers. Depends on `current_thread_info()`, `TS_SAVED_FP/TS_RESTORE_FP`, `implver()`, and Alpha FP instructions. Role: mediate between live hardware FP state and saved-thread state. Risks/study: preemption is disabled around access, and EV6 status handling intentionally merges hardware exception bits into software state.

## `sources/bpf-next/arch/alpha/include/asm/ftrace.h`
Purpose: empty placeholder for ftrace arch hooks. Key symbols: none. Role: satisfies include expectations. Risks/study: all Alpha ftrace specialization is absent here.

## `sources/bpf-next/arch/alpha/include/asm/futex.h`
Purpose: implements Alpha futex atomic ops and cmpxchg-inatomic on user memory. Key symbols: `__futex_atomic_op`, `arch_futex_atomic_op_inuser()`, `futex_atomic_cmpxchg_inatomic()`. Depends on `uaccess`, Alpha LL/SC (`ldl_l/stl_c`), barriers, and exception-table fixups. Risks/study: correctness depends on exception recovery and retry loops; arguments live in user memory and `access_ok()` gates only the initial range check.

## `sources/bpf-next/arch/alpha/include/asm/gct.h`
Purpose: Galaxy Configuration Tree node layout and search interface. Key symbols: `gct6_node`, `gct6_search_struct`, `GCT_NODE_PTR()`, `gct6_find_nodes()`. Depends on `hwrpb` FRU offset knowledge; role is walking firmware-provided topology/configuration data. Risks/study: `GCT_NODE_PTR()` does pointer arithmetic off `hwrpb`, so corrupted firmware metadata would be dangerous.

## `sources/bpf-next/arch/alpha/include/asm/hardirq.h`
Purpose: exposes `ack_bad_irq()` and otherwise defers to generic hardirq support. Key symbols: `ack_bad_irq`. Depends on `asm-generic/hardirq.h`; role is minor arch glue. Risks/study: handler implementation is elsewhere.

## `sources/bpf-next/arch/alpha/include/asm/hw_irq.h`
Purpose: Alpha IRQ-count globals and runtime IRQ-count selection. Key symbols: `irq_err_count`, per-CPU `irq_pmi_count`, `ACTUAL_NR_IRQS`. Depends on `alpha_mv` in generic builds; role is a small hardware-IRQ metadata header. Risks/study: `ACTUAL_NR_IRQS` may differ from compile-time `NR_IRQS`.

## `sources/bpf-next/arch/alpha/include/asm/hwrpb.h`
Purpose: defines the HWRPB firmware data structures, CPU/system IDs, and related tables. Key symbols: `INIT_HWRPB`, `struct pcb_struct`, `percpu_struct`, `crb_struct`, `memdesc_struct`, `hwrpb_struct`, `hwrpb_update_checksum()`. Depends on PAL/firmware ABI; role is foundational boot/runtime firmware interface data used across memory, console, CPU, and topology code. Risks/study: structure layouts are firmware ABI, and checksum covers everything before `chksum`.

## `sources/bpf-next/arch/alpha/include/asm/io.h`
Purpose: central Alpha I/O abstraction: identity mapping, HAE management, machine-vector dispatch, chipset selection, and generic access wrappers. Key symbols: `IDENT_ADDR`, `set_hae()`, `virt_to_phys()/phys_to_virt()`, `isa_virt_to_bus()`, `ioport_map()`, `ioremap()`, `read*/write*`, `ioread*/iowrite*`. Depends on `asm/machvec.h`, `asm/hwrpb.h`, chipset headers, `asm/io_trivial.h`, and Alpha barriers. Role: this is the integration hub that turns chipset-specific primitives into the standard Linux I/O API. Risks/study: barriers are intentionally inserted around most operations, generic vs non-generic kernels take very different paths, and deprecated ISA bus helpers only work for a limited direct-map range.

## `sources/bpf-next/arch/alpha/include/asm/io_trivial.h`
Purpose: macro-generated trivial I/O/MMIO implementations for chipsets with linear addressable spaces. Key symbols: `IO_CONCAT(__IO_PREFIX,...)` accessors and optional no-op `iounmap`. Depends on the including header to define `__IO_PREFIX` and `*_trivial_*` capability macros. Role: code generation template reused by multiple chipset headers. Risks/study: behavior is entirely controlled by including-context macros, so reading it in isolation requires knowing those definitions.

## `sources/bpf-next/arch/alpha/include/asm/irq.h`
Purpose: compile-time `NR_IRQS` selection across Alpha platforms and minor IRQ helpers. Key symbols: many `CONFIG_ALPHA_*` cases, `irq_canonicalize()`, `perf_irq`. Depends on Kconfig selection; role is sizing static IRQ tables and normalizing ISA IRQ 2 to 9. Risks/study: generic-kernel `NR_IRQS` is intentionally only an upper bound.

## `sources/bpf-next/arch/alpha/include/asm/irqflags.h`
Purpose: Alpha interrupt priority level definitions and local IRQ save/restore primitives. Key symbols: `IPL_*`, `getipl()`, `arch_local_irq_disable/save/enable/restore()`, `arch_irqs_disabled()`. Depends on PAL calls `rdps`/`swpipl`; role is the arch backend for Linux interrupt flag APIs. Risks/study: disabled-state check is defined as `flags == IPL_MAX`, matching this PAL model exactly.

## `sources/bpf-next/arch/alpha/include/asm/linkage.h`
Purpose: assembler helpers for weak syscalls and symbol aliases. Key symbols: `cond_syscall`, `SYSCALL_ALIAS`. Role: small assembly-linkage convenience header. Risks/study: pure build/link-time machinery.

## `sources/bpf-next/arch/alpha/include/asm/local.h`
Purpose: Alpha `local_t` implementation on top of `atomic_long_t`, with some custom LL/SC arithmetic. Key symbols: `local_t`, `local_add_return()`, `local_sub_return()`, `local_try_cmpxchg()`, `local_add_unless()`. Depends on atomic/percpu infrastructure. Risks/study: fastpath macros at the end are suspicious, especially `__local_dec(l)` incrementing instead of decrementing; that looks like a visible bug or at least something to verify against callers.

## `sources/bpf-next/arch/alpha/include/asm/machvec.h`
Purpose: runtime machine vector describing chipset- and platform-specific behavior. Key symbols: `struct alpha_machine_vector`, `alpha_mv`, fields for I/O ops, IRQ hooks, PCI hooks, HAE state, system-specific union. Depends on many forward declarations and is consumed heavily by `asm/io.h`, DMA, PCI, and init code. Risks/study: early fields are layout-sensitive for assembly (`entry.S` comment), so reordering would be unsafe.

## `sources/bpf-next/arch/alpha/include/asm/mc146818rtc.h`
Purpose: RTC/CMOS ISA-port access macros. Key symbols: `RTC_PORT`, `CMOS_READ`, `CMOS_WRITE`, `RTC_ALWAYS_BCD`. Depends on `asm/io.h`; role is the machine-dependent interface expected by RTC code. Risks/study: date register access is via simple index/data port macros, with no locking in this header.

## `sources/bpf-next/arch/alpha/include/asm/mce.h`
Purpose: common machine-check logout frame schemas for Alpha, especially EV5/EV6. Key symbols: `struct el_common`, `el_common_EV5_uncorrectable_mcheck`, `el_common_EV6_mcheck`. Depends on PAL/firmware error-frame format. Role: shared binary layout used by platform-specific machine-check handlers. Risks/study: fields are raw hardware/PAL snapshots, not normalized abstractions.

## `sources/bpf-next/arch/alpha/include/asm/mmu.h`
Purpose: defines Alpha MMU context storage type. Key symbols: `mm_context_t` as `unsigned long[NR_CPUS]`. Role: per-mm per-CPU ASN/version tracking storage used by `mmu_context.h`. Risks/study: ties context representation directly to CPU count.

## `sources/bpf-next/arch/alpha/include/asm/mmu_context.h`
Purpose: Alpha ASN-based MM context allocation, switch, activation, and lazy-TLB hooks. Key symbols: `MAX_ASN`, `cpu_last_asn`, `__get_new_mm_context()`, `ev5_switch_mm()`, `check_mmu_context()`, `init_new_context()`, `enter_lazy_tlb()`. Depends on `asm/pal.h`, `asm/smp.h`, `asm/io.h` for `virt_to_phys`, and thread PCB layout. Risks/study: correctness depends on ASN versioning and SMP `need_new_asn/asn_lock` handshakes; stale contexts are invalidated by zeroing `mm->context[cpu]`.

## `sources/bpf-next/arch/alpha/include/asm/module.h`
Purpose: Alpha module-arch metadata. Key symbols: `struct mod_arch_specific { gotsecindex; }`, `ARCH_SHF_SMALL`, `.got` section emission under `MODULE`. Depends on ELF small-data conventions. Role: tracks module GOT section handling. Risks/study: small-data/GOT behavior matters for relocations and per-cpu/module codegen.

## `sources/bpf-next/arch/alpha/include/asm/page.h`
Purpose: basic page types, page-offset constants, and physical/virtual conversion macros. Key symbols: `pte_t/pmd_t/pgd_t/pgprot_t`, `PAGE_OFFSET`, `__pa/__va`, `virt_to_page`, `virt_addr_valid`. Depends on `vdso/page.h`, memory-model generics, and optional strict typechecks. Risks/study: `PAGE_OFFSET` differs with `USE_48_BIT_KSEG`, influencing all address arithmetic.

## `sources/bpf-next/arch/alpha/include/asm/pal.h`
Purpose: inline wrappers for Alpha PALcode calls, TLB invalidation helpers, and QEMU cserve hooks. Key symbols: `imb`, `draina`, generated `rdps/swpipl/...`, `tbi()/tbia()/tbiap()`, `qemu_get_walltime()` and friends. Depends on PAL op numbers from `uapi/asm/pal.h`. Role: low-level architectural control surface used by MMU, IRQ, timing, and firmware-adjacent code. Risks/study: register constraints/clobbers are hand-written and part of the ABI contract with PAL.

## `sources/bpf-next/arch/alpha/include/asm/parport.h`
Purpose: parport discovery glue, mapping non-PCI probing to ISA probing. Key symbols: `parport_pc_find_nonpci_ports()`. Role: trivial arch adaptation for `parport_pc`. Risks/study: no Alpha-specific probing logic beyond reusing ISA path.

## `sources/bpf-next/arch/alpha/include/asm/pci.h`
Purpose: Alpha PCI host-controller representation and arch PCI helpers. Key symbols: `struct pci_controller`, `pcibios_assign_all_busses()`, `PCIBIOS_MIN_IO/MEM`, `pci_domain_nr()`, `pci_proc_domain()`, `isa_bridge`, legacy mmap/read/write declarations. Depends on `alpha_mv`, DMA/IOMMU types, and PCI core types. Role: ties Alpha hose/topology concepts into the generic PCI subsystem. Risks/study: user-visible hose base reporting distinguishes sparse vs dense mappings and preserves legacy userspace expectations.

## `sources/bpf-next/arch/alpha/include/asm/percpu.h`
Purpose: documents Alpha module/per-cpu GP displacement issue and defers to generic percpu support. Key symbols: none beyond comment. Role: marks why `CONFIG_ARCH_MODULE_NEEDS_WEAK_PER_CPU` matters on Alpha. Risks/study: the note is important for module ABI/codegen, even though code is generic.

## `sources/bpf-next/arch/alpha/include/asm/perf_event.h`
Purpose: empty placeholder for perf-event arch header. Key symbols: none. Role: include-path compatibility only. Risks/study: no Alpha perf event specifics in this subset.

## `sources/bpf-next/arch/alpha/include/asm/pgalloc.h`
Purpose: page-table allocation/population helpers. Key symbols: `pmd_populate()`, `pmd_populate_kernel()`, `pud_populate()`, `pgd_alloc()`. Depends on `page_to_pa()`, `PAGE_OFFSET`, and generic pgalloc. Role: wires Alpha page table encoding into generic MM allocation flows. Risks/study: `pmd_populate()` stores kernel virtual PTE page addresses in Alpha-specific encoded form.

## `sources/bpf-next/arch/alpha/include/asm/pgtable.h`
Purpose: Alpha page-table geometry, PTE bit definitions, protection macros, swap encoding, and basic page-table walkers. Key symbols: `PMD_SHIFT/PGDIR_SHIFT`, `_PAGE_*`, `PAGE_*` protections, `PHYS_TWIDDLE()`, `pfn_pte()`, `pte_*` state transforms, `pmd_offset()`, `pte_offset_kernel()`, swap helpers. Depends on `asm/page.h`, `asm/processor.h`, `asm/setup.h`, page-table-check, and SMP barriers. Risks/study: Alpha uses software-managed accessed/dirty semantics, `PHYS_TWIDDLE()` is a compatibility hack for buggy userspace on some EV6-class systems, and pointer-chasing walkers need `smp_rmb()` for dependent-load ordering.

## `sources/bpf-next/arch/alpha/include/asm/processor.h`
Purpose: process address-space constants and a few CPU/thread helpers. Key symbols: `TASK_SIZE`, `STACK_TOP`, `TASK_UNMAPPED_BASE`, `start_thread()`, `KSTK_EIP`, `KSTK_ESP`, `prefetch/prefetchw`. Depends on ptrace/thread-info conventions. Role: provides core arch process model constants. Risks/study: user VA is fixed at 42 bits in this header.

## `sources/bpf-next/arch/alpha/include/asm/ptrace.h`
Purpose: Alpha ptrace/register helpers. Key symbols: `arch_has_single_step()`, `user_mode()`, `instruction_pointer()`, `task_pt_regs()`, `current_pt_regs()`, `force_successful_syscall_return()`. Depends on `uapi/asm/ptrace.h` and `PAGE_SIZE`/thread-stack layout. Role: translates between generic tracing code and Alpha register/frame conventions. Risks/study: `pt_regs` lives at the end of the 2-page thread stack.

## `sources/bpf-next/arch/alpha/include/asm/rwonce.h`
Purpose: Alpha-specific `READ_ONCE` strengthening for SMP. Key symbols: `__READ_ONCE(x)` adds `mb()`. Depends on `asm/barrier.h` and generic rwonce. Role: compensates for Alpha’s reordering of address-dependent loads. Risks/study: the comment is the key design note; Alpha needs stronger semantics than most architectures.

## `sources/bpf-next/arch/alpha/include/asm/seccomp.h`
Purpose: seccomp arch identity constants. Key symbols: `SECCOMP_ARCH_NATIVE`, `SECCOMP_ARCH_NATIVE_NR`, `SECCOMP_ARCH_NATIVE_NAME`. Depends on Alpha syscall numbering and audit arch ID. Role: binds seccomp filters to the Alpha ABI. Risks/study: straightforward ABI declaration.

## `sources/bpf-next/arch/alpha/include/asm/serial.h`
Purpose: default 8250 serial-port definitions for Alpha. Key symbols: `BASE_BAUD`, `STD_COM_FLAGS`, `SERIAL_PORT_DFNS`. Depends on `CONFIG_SERIAL_8250_DETECT_IRQ` and generic serial core expectations. Role: provides legacy COM port defaults. Risks/study: assumes a 1.8432 MHz UART clock.

## `sources/bpf-next/arch/alpha/include/asm/setup.h`
Purpose: boot/kernel placement constants and boot parameter block layout. Key symbols: `KERNEL_START_PHYS`, `KERNEL_START`, `SWAPPER_PGD`, `COMMAND_LINE`, `INITRD_START/SIZE`. Depends on `PAGE_OFFSET` and `absolute_pointer()` semantics from included uapi. Role: early boot memory map contract between bootloader and kernel. Risks/study: `KERNEL_START_PHYS` changes under `CONFIG_ALPHA_LEGACY_START_ADDRESS`; comments call out Wildfire/Titan/Marvel requirements.

## `sources/bpf-next/arch/alpha/include/asm/sfp-machine.h`
Purpose: Alpha backend configuration for software floating-point emulation. Key symbols: `_FP_*` word-size/meat macros, NaN preference logic, rounding-mode constants from FPCR, exception-flag mapping. Depends on glibc-style soft-fp framework and Alpha FPCR/SWCR definitions. Role: tells generic soft-fp code how Alpha wants operations, NaNs, and exceptions handled. Risks/study: NaN choice explicitly prefers operand `Fb` then `Fa`, matching the cited architecture behavior.

## `sources/bpf-next/arch/alpha/include/asm/shmparam.h`
Purpose: shared-memory attach alignment. Key symbols: `SHMLBA PAGE_SIZE`. Role: SysV SHM ABI constant. Risks/study: no extra Alpha quirk beyond page-size alignment.

## `sources/bpf-next/arch/alpha/include/asm/signal.h`
Purpose: kernel-side Alpha signal-set and legacy signal-action definitions. Key symbols: `_NSIG=64`, `sigset_t`, `struct osf_sigaction`, `__ARCH_HAS_KA_RESTORER`. Depends on uapi signal definitions and `sigcontext`. Role: bridges Linux and Digital Unix–style signal ABI details. Risks/study: explicitly diverges from some historical libc expectations if userspace mismatches headers.

## `sources/bpf-next/arch/alpha/include/asm/smp.h`
Purpose: SMP CPU-ID access, per-CPU Alpha CPUinfo, and IPI hook declarations. Key symbols: `__hard_smp_processor_id()`, `struct cpuinfo_alpha`, `cpu_data`, `arch_send_call_function_*`. Depends on PAL `whami`, `thread_info`, and `irq.h` under SMP. Role: core Alpha SMP metadata and CPU-local state definitions. Risks/study: comment notes hardware `whami` can be bogus beyond 8 bits on Cabrio.

## `sources/bpf-next/arch/alpha/include/asm/socket.h`
Purpose: Alpha-specific socket flag override. Key symbols: `SOCK_NONBLOCK 0x40000000`. Role: avoids collision with Alpha `O_NONBLOCK` bit assignments. Risks/study: user ABI detail; mismatched headers would break socket-type flags.

## `sources/bpf-next/arch/alpha/include/asm/sparsemem.h`
Purpose: sparsemem sizing constants. Key symbols: `SECTION_SIZE_BITS 27`, `MAX_PHYSMEM_BITS 48`. Depends on `CONFIG_SPARSEMEM`. Role: informs generic sparsemem layout about Alpha physical address limits. Risks/study: comment ties `48` to architecture manual maximum.

## `sources/bpf-next/arch/alpha/include/asm/special_insns.h`
Purpose: wrappers for Alpha implementation-version and architectural-mask instructions. Key symbols: `implver_enum`, `implver()`, `amask_enum`, `amask(mask)`. Depends on config-selected CPU families and inline asm. Role: runtime/compile-time feature detection used by ELF, FPU, and other low-level code. Risks/study: generic kernels use the real instruction; non-generic builds constant-fold `implver()`.

## `sources/bpf-next/arch/alpha/include/asm/spinlock.h`
Purpose: Alpha spinlock and rwlock primitives using LL/SC and explicit memory barriers. Key symbols: `arch_spin_lock/unlock/trylock`, `arch_read_lock`, `arch_write_lock`, `arch_read_unlock`, `arch_write_unlock`. Depends on `arch_spinlock_t/arch_rwlock_t`, barriers, and processor relax semantics. Risks/study: fairness is explicitly not guaranteed; retry loops are hand-coded assembly and central to SMP correctness.

## `sources/bpf-next/arch/alpha/include/asm/spinlock_types.h`
Purpose: defines raw Alpha spinlock/rwlock storage types. Key symbols: `arch_spinlock_t`, `arch_rwlock_t`, unlocked initializers. Role: low-level lock type ABI consumed by generic spinlock headers. Risks/study: single `volatile unsigned int lock` backing means semantics live entirely in `spinlock.h`.

## `sources/bpf-next/arch/alpha/include/asm/string.h`
Purpose: declares/overrides optimized string and memory routines for Alpha. Key symbols: `memcpy` builtin alias, `__memset` inline chooser, `memset16()`, many `__HAVE_ARCH_*` markers. Depends on out-of-line optimized implementations and compiler builtins. Role: steers generic/kernel code toward Alpha-tuned memory ops. Risks/study: `memset` naming workaround exists specifically for GCC 3.x recursive-inline issues.

## `sources/bpf-next/arch/alpha/include/asm/switch_to.h`
Purpose: task-switch macro wrapper. Key symbols: `alpha_switch_to()`, `switch_to(P,N,L)`. Depends on `virt_to_phys(&task_thread_info(N)->pcb)` and `check_mmu_context()`. Role: integrates low-level context switch with MMU ASN maintenance. Risks/study: PCB physical address is passed directly to assembly switch code.

## `sources/bpf-next/arch/alpha/include/asm/syscall.h`
Purpose: Alpha syscall ABI helpers for tracing/seccomp/audit paths. Key symbols: `syscall_get_arch()`, `syscall_get_return_value()`, `syscall_get_nr()/set_nr()`, argument getters/setters, `syscall_set_return_value()`, `syscall_rollback()`. Depends on `pt_regs` register layout and audit constants. Role: documents and codifies Alpha’s convention of `r0` as value and `r19/a3` as error flag. Risks/study: helpers intentionally distinguish mutable active syscall number `r1` from original `r2`.

## `sources/bpf-next/arch/alpha/include/asm/thread_info.h`
Purpose: Alpha `thread_info` layout, low-level thread flags, unaligned-access policy bits, and lazy FPU save hook. Key symbols: `struct thread_info`, `INIT_THREAD_INFO`, `current_thread_info()`, `THREAD_SIZE`, `TIF_*`, `TS_*`, `save_fpu()`. Depends on `pcb_struct`, `task_struct`, and uaccess/sysinfo definitions. Role: central per-thread low-level state shared by assembly, syscall entry, scheduling, and FPU code. Risks/study: flag bit placement is constrained by assembly/immediate-mask use; `thread_info` is the real owner of saved FP state.

## `sources/bpf-next/arch/alpha/include/asm/timex.h`
Purpose: Alpha timing constants and cycle-counter accessor. Key symbols: `CLOCK_TICK_RATE 32768`, `get_cycles()` using `rpcc`. Role: arch hook for timekeeping/scheduler heuristics. Risks/study: only low 32 bits are treated as continuously useful, per the comment.

## `sources/bpf-next/arch/alpha/include/asm/tlb.h`
Purpose: Alpha TLB teardown helpers for generic MM code. Key symbols: `__pte_free_tlb`, `__pmd_free_tlb`. Depends on `tlb_remove_ptdesc()` and Alpha page-table descriptor conversions. Role: plugs Alpha page-table pages into generic TLB gather/free paths. Risks/study: tiny but MM-critical.

## `sources/bpf-next/arch/alpha/include/asm/tlbflush.h`
Purpose: Alpha TLB flush operations for current/other MM contexts. Key symbols: `ev5_flush_tlb_current()`, `ev5_flush_tlb_current_page()`, `flush_tlb*` inline wrappers, SMP extern declarations. Depends on `__load_new_mm_context()`, PAL `tbi/tbia`, and `mm->context`. Role: invalidation strategy is mostly “new ASN for current mm, zero context for others.” Risks/study: executable-page flushes force full context reload because Alpha cannot invalidate a single I-cache page.

## `sources/bpf-next/arch/alpha/include/asm/topology.h`
Purpose: Alpha topology include shim. Key symbols: none local. Depends on generic topology and Alpha SMP/NUMA/machvec headers. Role: exposes generic topology APIs with Alpha prerequisites included. Risks/study: actual topology specialization is not in this subset.

## `sources/bpf-next/arch/alpha/include/asm/types.h`
Purpose: re-exports uapi Alpha types. Key symbols: none local. Role: kernel include-path bridge. Risks/study: placeholder only.

## `sources/bpf-next/arch/alpha/include/asm/uaccess.h`
Purpose: user-memory access primitives, exception-table emission, copy/clear helpers. Key symbols: `get_user/put_user`, `EXC`, `__get_user_*`, `__put_user_*`, `raw_copy_{to,from}_user()`, `clear_user()`. Depends on `access_ok`, Alpha load/store assembly, and `asm/extable.h`. Role: foundational safe user-access layer used by syscalls, futexes, signal code, etc. Risks/study: recovery relies on hand-built `__ex_table` entries; loads/stores are direct because kernel/user share address space, so fault fixup is the safety mechanism.

## `sources/bpf-next/arch/alpha/include/asm/ucontext.h`
Purpose: Alpha `ucontext` layout for signal frames. Key symbols: `struct ucontext` with `uc_osf_sigmask`, `sigcontext`, `sigset_t`. Depends on signal ABI types. Role: user-visible signal ABI structure. Risks/study: field ordering is ABI-sensitive, especially the legacy OSF mask placement.

## `sources/bpf-next/arch/alpha/include/asm/unistd.h`
Purpose: exports syscall count and arch “want” selections for generic syscall code. Key symbols: `NR_syscalls`, `__ARCH_WANT_*`. Depends on uapi syscall numbers. Role: tells generic kernel which legacy syscall entry points Alpha still supports. Risks/study: mostly build-time feature selection.

## `sources/bpf-next/arch/alpha/include/asm/user.h`
Purpose: Alpha core-dump `struct user` definition. Key symbols: `struct user`, register array sizing via `EF_SIZE/8+32`, text/data/stack size/address fields. Depends on ptrace/reg/page headers. Role: user-space debugger/core-file ABI. Risks/study: layout is debugger-facing and should be treated as stable ABI.

## `sources/bpf-next/arch/alpha/include/asm/vga.h`
Purpose: VGA text/VRAM access helpers that understand Alpha MMIO vs normal RAM and optional VGA hose relocation. Key symbols: `scr_writew/readw/memsetw`, `vga_readb/writeb`, `FIXUP_IOADDR_VGA`, `FIXUP_MEMADDR_VGA`, `VGA_MAP_MEM`. Depends on `asm/io.h`, optional `CONFIG_VGA_HOSE`, and `pci_vga_hose`. Risks/study: helpers branch on `__is_ioaddr()`, so address classification from `asm/io.h` directly affects console correctness.

## `sources/bpf-next/arch/alpha/include/asm/vmalloc.h`
Purpose: empty placeholder for vmalloc arch hooks. Key symbols: none. Role: include compatibility only. Risks/study: no Alpha-specific vmalloc tuning here.

## `sources/bpf-next/arch/alpha/include/asm/word-at-a-time.h`
Purpose: Alpha implementation of generic zero-byte scanning primitives. Key symbols: `has_zero()`, `prep_zero_mask()`, `find_zero()`, `zero_bytemask()`. Depends on `__kernel_cmpbge` and optionally `__kernel_cttz`. Role: supports fast string/memchr-style generic routines. Risks/study: non-EV67 fallback does a manual bit search; zero-mask format is Alpha-specific.

## `sources/bpf-next/arch/alpha/include/asm/wrperfmon.h`
Purpose: constants for the `wrperfmon` PAL call across EV5/EV6/EV67 families. Key symbols: `PERFMON_CMD_*`, `EV5/EV6/EV67_PCTR_*` masks/shifts/events. Depends on PAL perfmon interface and CPU generation. Role: shared ABI/constants layer for performance-counter control code. Risks/study: comments call out an architecture-manual misprint and corrected event-mask interpretation.

## `sources/bpf-next/arch/alpha/include/uapi/asm/Kbuild`
Purpose: UAPI build rule for generated syscall header. Key symbols: `generated-y += unistd_32.h`. Role: tells Kbuild to emit the syscall-number header for userspace. Risks/study: build metadata only.

## `sources/bpf-next/arch/alpha/include/uapi/asm/a.out.h`
Purpose: Alpha/OSF1 ECOFF `a.out` userspace ABI structures and helper macros. Key symbols: `filehdr`, `aouthdr`, `scnhdr`, `exec`, `N_TXTOFF()`. Depends on fixed-size Linux integer types. Role: user ABI for old executable/debug formats. Risks/study: layout and macro semantics are legacy ABI, not generic Linux `a.out`.

## `sources/bpf-next/arch/alpha/include/uapi/asm/auxvec.h`
Purpose: Alpha-specific auxvec keys. Key symbols: `AT_L1I_CACHESHAPE`..`AT_L3_CACHESHAPE`, `AT_VECTOR_SIZE_ARCH`. Role: user ABI for exposing cache topology to the dynamic loader/userspace. Risks/study: `AT_VECTOR_SIZE_ARCH` must stay in sync with kernel `ARCH_DLINFO`.

## `sources/bpf-next/arch/alpha/include/uapi/asm/bitsperlong.h`
Purpose: declares Alpha as 64-bit long architecture. Key symbols: `__BITS_PER_LONG 64`. Role: UAPI compile-time contract. Risks/study: none beyond ABI expectations.

## `sources/bpf-next/arch/alpha/include/uapi/asm/byteorder.h`
Purpose: declares Alpha UAPI byte order. Key symbols: include of little-endian definitions. Role: user ABI endianness marker. Risks/study: Alpha Linux is little-endian here.

## `sources/bpf-next/arch/alpha/include/uapi/asm/compiler.h`
Purpose: user-visible/compiler-visible Alpha builtins and fallback asm wrappers for byte extract/insert, population count, cttz/ctlz, and BWX loads/stores. Key symbols: `__kernel_ins*`, `__kernel_ext*`, `__kernel_cmpbge`, `__kernel_cttz/ctlz/ctpop`, optional `__kernel_ldbu/stw` macros. Depends on GCC version and CPU feature macros like `__alpha_cix__`/`__alpha_bwx__`. Risks/study: semantics vary by compiler/feature availability, but macro names are used throughout low-level arch code.

## `sources/bpf-next/arch/alpha/include/uapi/asm/console.h`
Purpose: UAPI constants for console callback routines and environment variables. Key symbols: `CCB_*`, `ENV_*`. Role: ABI between userspace/firmware-aware tools and Alpha console services. Risks/study: numeric assignments matter for firmware compatibility.

## `sources/bpf-next/arch/alpha/include/uapi/asm/errno.h`
Purpose: Alpha-specific errno number assignments. Key symbols: redefined `EAGAIN`, `EDEADLK`, many socket/stream/filesystem errors. Role: user ABI contract; values differ from some generic expectations. Risks/study: code assuming generic errno numbering would be wrong on Alpha.

## `sources/bpf-next/arch/alpha/include/uapi/asm/fcntl.h`
Purpose: Alpha-specific open/fcntl flag definitions and values. Key symbols: `O_*`, `__O_SYNC`, `F_*` lock/cmd values. Role: userspace ABI for file-opening and locking flags. Risks/study: `O_NONBLOCK` bit assignment forces separate socket `SOCK_NONBLOCK`, and `O_SYNC` is deliberately defined in terms of `__O_SYNC|O_DSYNC`.

## `sources/bpf-next/arch/alpha/include/uapi/asm/fpu.h`
Purpose: UAPI FPCR bit definitions and software IEEE-state encoding/conversion helpers. Key symbols: `FPCR_*`, `IEEE_TRAP_ENABLE_*`, `IEEE_STATUS_*`, `ieee_swcr_to_fpcr()`, `ieee_fpcr_to_swcr()`. Role: user/kernel shared ABI for floating-point control and exception state. Risks/study: software and hardware bit layouts intentionally differ; conversion helpers are essential.

## `sources/bpf-next/arch/alpha/include/uapi/asm/gentrap.h`
Purpose: UAPI gentrap cause codes. Key symbols: `GEN_INTOVF` through `GEN_SUBRNG7`. Role: user-generated PAL trap ABI, kept compatible with OSF/1. Risks/study: values are negative and reserved ranges are documented.

## `sources/bpf-next/arch/alpha/include/uapi/asm/ioctl.h`
Purpose: Alpha ioctl number encoding scheme. Key symbols: `_IOC_*` bit widths/shifts, `_IO/_IOR/_IOW/_IOWR`, decode helpers. Role: userspace ABI for constructing and interpreting ioctl numbers. Risks/study: differs from the old “anything goes” Linux scheme by design, partly for OSF/1 compatibility.

## `sources/bpf-next/arch/alpha/include/uapi/asm/ioctls.h`
Purpose: Alpha UAPI ioctl number catalog for tty/serial/socket-style interfaces. Key symbols: `FIOCLEX`, `TCGETS`, `TIOCM*`, `TIOCSER*`, `TIOCGISO7816`, etc. Depends on `asm/ioctl.h`. Role: numeric ABI surface used directly by libc and applications. Risks/study: some values use raw literals while others use `_IO*` macros, so compatibility, not uniform style, is the priority.

## `sources/bpf-next/arch/alpha/include/uapi/asm/mman.h`
Purpose: Alpha mmap/mprotect/madvise/mlock/pkey flag values. Key symbols: `PROT_*`, `MAP_*`, `MS_*`, `MCL_*`, `MADV_*`, `PKEY_*`. Role: user ABI for virtual memory syscalls. Risks/study: `MAP_TYPE`/`MAP_FIXED` values are Alpha-specific and comments note OSF/1 compatibility quirks.

## `sources/bpf-next/arch/alpha/include/uapi/asm/pal.h`
Purpose: UAPI PALcode operation numbers. Key symbols: `PAL_halt`, `PAL_callsys`, `PAL_swpctx`, `PAL_tbi`, `PAL_whami`, etc. Role: numeric ABI consumed by low-level asm wrappers and possibly PAL-aware tools. Risks/study: split between common, VMS-specific, and OSF-specific PAL calls is explicit.

## `sources/bpf-next/arch/alpha/include/uapi/asm/param.h`
Purpose: Alpha user ABI timing/page constants. Key symbols: `__USER_HZ 1024`, `EXEC_PAGESIZE 8192`. Role: exported process/timing constants. Risks/study: `__USER_HZ` differs from many architectures.

## `sources/bpf-next/arch/alpha/include/uapi/asm/posix_types.h`
Purpose: Alpha UAPI POSIX base types. Key symbols: `__kernel_ino_t`, `__kernel_sigset_t`. Role: foundational libc/kernel ABI type definitions. Risks/study: small but pervasive; mismatches would ripple through many syscalls.
