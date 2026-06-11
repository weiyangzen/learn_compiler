## `sources/bpf-next/arch/powerpc/include/asm/fadump-internal.h`
- Purpose: internal PowerPC firmware-assisted dump definitions; full implementation when `CONFIG_PRESERVE_FA_DUMP` is off, reduced state carrier when it is on.
- Important symbols: `FADUMP_MAX_MEM_REGS`, boot-memory sizing limit `MAX_BOOT_MEM_RATIO`, command IDs `FADUMP_REGISTER/UNREGISTER/INVALIDATE`, magic/version constants for crash headers, `fadump_str_to_u64()`, `struct fadump_crash_info_header`, `struct fadump_mrange_info`, `struct fw_dump`, `struct fadump_ops`.
- Dependencies/integration: depends on `pt_regs`, `cpumask`, `seq_file`, platform DT scanners `rtas_fadump_dt_scan()` and `opal_fadump_dt_scan()` behind `CONFIG_PPC_PSERIES` / `CONFIG_PPC_POWERNV`; `fw_dump.ops` is the platform dispatch surface.
- Risks/study notes: header versioning rules are explicit and ABI-like; appended-only growth is required. `fw_dump` contains many fixed-size arrays keyed by `FADUMP_MAX_MEM_REGS`, so region-count handling is a likely audit point.

## `sources/bpf-next/arch/powerpc/include/asm/fadump.h`
- Purpose: public PowerPC fadump interface exported to the rest of the kernel.
- Important symbols: `crashing_cpu`, `setup_fadump()`, `is_fadump_active()`, `should_fadump_crash()`, `crash_fadump()`, `fadump_cleanup()`, `fadump_setup_param_area()`, `fadump_append_bootargs()`, `early_init_dt_scan_fw_dump()`, `fadump_reserve_mem()`, `fadump_cma_init()`.
- Dependencies/integration: almost everything is gated by `CONFIG_FA_DUMP`; preserve-only flows still expose early DT scan and reservation when either `CONFIG_FA_DUMP` or `CONFIG_PRESERVE_FA_DUMP` is set; CMA hook appears only with `CONFIG_CMA`.
- Risks/study notes: non-fadump builds get inline no-op stubs, so callers can compile unconditionally; behavior differences are entirely configuration-driven.

## `sources/bpf-next/arch/powerpc/include/asm/feature-fixups.h`
- Purpose: assembler/C macro framework for emitting alternative instruction sequences and fixup tables keyed to CPU, MMU, firmware, and mitigation features.
- Important symbols: `FTR_ENTRY_LONG`, `FTR_ENTRY_OFFSET`, `BEGIN_*_FTR_SECTION`, `FTR_SECTION_ELSE`, `ALT_*_FTR_SECTION_END`, `CHECK_ALT_SIZE`, mitigation fixup section macros like `STF_ENTRY_BARRIER_FIXUP_SECTION`, `RFI_FLUSH_FIXUP_SECTION`, `NOSPEC_BARRIER_FIXUP_SECTION`.
- Dependencies/integration: relies on section layout and later runtime patching via `apply_feature_fixups()`, `update_mmu_feature_fixups()`, `setup_feature_keys()`. C helpers generate inline asm strings with `ASM_FTR_IF*` macros.
- Risks/study notes: section entries store relative offsets, not absolute pointers, to support vDSO/shared use. Else-path size must not exceed primary path; clang gets a distinct `.org` workaround.

## `sources/bpf-next/arch/powerpc/include/asm/firmware.h`
- Purpose: central firmware feature bit definitions and capability queries for PowerPC platforms.
- Important symbols: many `FW_FEATURE_*` bitmasks, aggregate enums such as `FW_FEATURE_PSERIES_POSSIBLE`, `FW_FEATURE_POSSIBLE`, `FW_FEATURE_ALWAYS`, global `powerpc_firmware_features`, macro `firmware_has_feature()`, NMI-related globals `fwnmi_active`, `ibm_nmi_interlock_token`.
- Dependencies/integration: configuration combines possible/always features for pSeries, PowerNV, PS3, native hash MMU; `pseries_probe_fw_features()` is enabled only for `CONFIG_PPC_PSERIES`. Fixup sections use `__start___fw_ftr_fixup`.
- Risks/study notes: feature checks are split between compile-time “always” and runtime-discovered “possible”; consumers need to understand that `firmware_has_feature()` short-circuits on compile-time guarantees.

## `sources/bpf-next/arch/powerpc/include/asm/fixmap.h`
- Purpose: PowerPC fixed virtual-address mapping definitions for early/compile-time virtual slots.
- Important symbols: `enum fixed_addresses`, early debug slots, optional `FIX_KMAP_*`, IMMR slots for `PPC_8xx`/`PPC_83xx`, boot-time bitmap slots `FIX_BTMAP_*`, `FIXADDR_START`, `FIXMAP_*_SIZE`, `__set_fixmap()`.
- Dependencies/integration: depends on page-table types, `map_kernel_page()`, `unmap_kernel_page()`, and generic fixmap helpers from `asm-generic/fixmap.h`; highmem builds consume the `FIX_KMAP` range.
- Risks/study notes: `__set_fixmap()` enforces bounds with `BUILD_BUG_ON` for constant indexes and `WARN_ON` otherwise. PPC64 additionally checks total fixmap size against `FIXADDR_SIZE`.

## `sources/bpf-next/arch/powerpc/include/asm/floppy.h`
- Purpose: PowerPC-specific glue for the floppy driver, including a software “virtual DMA” fallback and ISA DMA setup.
- Important symbols: register and DMA helper macros `fd_inb`, `fd_outb`, `fd_dma_setup`; `struct fd_dma_ops`; state like `virtual_dma_count`, `doing_vdma`, `fd_ops`; handlers `floppy_hardint()`, `vdma_dma_setup()`, `hard_dma_setup()`, `fd_request_dma()`.
- Dependencies/integration: integrates with generic floppy code via `floppy_interrupt`, ISA DMA API, PCI DMA mapping through `isa_bridge_pcidev`, and platform capability flag `can_use_virtual_dma`.
- Risks/study notes: this header defines substantial static code/data, not just declarations. `hard_dma_setup()` caches the previous DMA mapping and only unmaps on change, so lifetime correctness matters.

## `sources/bpf-next/arch/powerpc/include/asm/fprobe.h`
- Purpose: PowerPC adjustment layer on top of generic `fprobe` definitions.
- Important symbols: for `CONFIG_64BIT`, it overrides `FPROBE_HEADER_MSB_PATTERN` to derive the high-bit pattern from `PAGE_OFFSET`.
- Dependencies/integration: depends entirely on `asm-generic/fprobe.h` and the generic header-mask scheme.
- Risks/study notes: tiny header, but it hard-codes address-class expectations for 64-bit kernels.

## `sources/bpf-next/arch/powerpc/include/asm/fpu.h`
- Purpose: minimal kernel FPU usage API for PowerPC.
- Important symbols: `kernel_fpu_available()`, `kernel_fpu_begin()`, `kernel_fpu_end()`.
- Dependencies/integration: uses `cpu_has_feature(CPU_FTR_FPU_UNAVAILABLE)`, `enable_kernel_fp()`, `disable_kernel_fp()`, and preemption control.
- Risks/study notes: callers must pair begin/end correctly; the interface only serializes with preemption, not broader locking.

## `sources/bpf-next/arch/powerpc/include/asm/fsl_gtm.h`
- Purpose: public API for Freescale General-purpose Timers Module 16-bit timers.
- Important symbols: `struct gtm_timer` register pointers and IRQ metadata; APIs `gtm_get_timer16()`, `gtm_get_specific_timer16()`, `gtm_set_timer16()`, `gtm_set_exact_timer16()`, `gtm_stop_timer16()`, `gtm_ack_timer16()`.
- Dependencies/integration: depends on MMIO typed pointers and an opaque owning `struct gtm`; consumers use it as a timer resource allocator/controller.
- Risks/study notes: register pointers are all per-timer fields, so misuse after `gtm_put_timer16()` is a likely lifetime hazard.

## `sources/bpf-next/arch/powerpc/include/asm/fsl_hcalls.h`
- Purpose: inline Freescale hypervisor call wrapper API over ePAPR hypercall entry.
- Important symbols: hypercall numbers `FH_*`, `FH_HCALL_TOKEN()`, inline wrappers such as `fh_send_nmi()`, `fh_partition_get_dtprop()`, `fh_partition_memcpy()`, `fh_dma_enable()`, `fh_get_core_state()`, and ABI structs like `struct fh_sg_list`.
- Dependencies/integration: depends on `asm/epapr_hcalls.h`, register-clobber macros `EV_HCALL_CLOBBERS*`, and `CONFIG_PHYS_64BIT` to split 64-bit physical addresses across registers.
- Risks/study notes: these wrappers encode calling convention directly in inline asm and are ABI-sensitive. `fh_partition_get_dtprop()` mutates `*propvalue_len` from `r4`, so caller buffer sizing logic is important.

## `sources/bpf-next/arch/powerpc/include/asm/fsl_lbc.h`
- Purpose: register map, bitfields, and helper API for the Freescale Local Bus Controller and UPM engine.
- Important symbols: `struct fsl_lbc_bank`, `struct fsl_lbc_regs`, extensive `BR_*`, `OR_*`, `LTESR_*`, `LBCR_*`, `FMR_*`, `FIR_*`, `FCR_*`, `FPAR_*` constants; `struct fsl_upm`; helpers `fsl_upm_start_pattern()` and `fsl_upm_end_pattern()`; `struct fsl_lbc_ctrl`.
- Dependencies/integration: heavy MMIO dependence via `in_be32`, `clrsetbits_be32`, `cpu_relax`; exported discovery functions `fsl_lbc_find()`, `fsl_upm_find()`, `fsl_upm_run_pattern()`, controller singleton `fsl_lbc_ctrl_dev`.
- Risks/study notes: this is effectively a hardware programming manual in C. Busy-waiting in `fsl_upm_end_pattern()` assumes the operation bit clears; failure there would hang.

## `sources/bpf-next/arch/powerpc/include/asm/fsl_pamu_stash.h`
- Purpose: declaration surface for Freescale PAMU cache-stash configuration.
- Important symbols: `enum pamu_stash_target` (`L1/L2/L3`) and `fsl_pamu_configure_l1_stash(struct iommu_domain *, u32 cpu)`.
- Dependencies/integration: integrates with IOMMU domains; only L1 stash configuration is declared here despite broader stash target enum.
- Risks/study notes: small API header; actual semantics of per-CPU stash selection are elsewhere.

## `sources/bpf-next/arch/powerpc/include/asm/fsl_pm.h`
- Purpose: platform power-management interface for Freescale/QorIQ-class PowerPC systems.
- Important symbols: state constants `E500_PM_*`, platform sleep constants, flags `FSL_PM_SLEEP` / `FSL_PM_DEEP_SLEEP`, `struct fsl_pm_ops`, global `qoriq_pm_ops`, `fsl_rcpm_init()`.
- Dependencies/integration: consumers call through `qoriq_pm_ops` for CPU state transitions, interrupt masking, timebase freezing, IP power retention, and platform sleep entry.
- Risks/study notes: ops table mixes per-CPU and platform-wide actions; null-pointer handling is up to callers, not the header.

## `sources/bpf-next/arch/powerpc/include/asm/ftrace.h`
- Purpose: PowerPC architecture glue for function tracing, dynamic ftrace, graph tracing, syscall symbol matching, and per-CPU enable/disable.
- Important symbols: `MCOUNT_ADDR`, `MCOUNT_INSN_SIZE`, `FTRACE_MCOUNT_MAX_OFFSET`, `prepare_ftrace_return()`, `struct dyn_arch_ftrace`, `arch_ftrace_get_regs()`, perf-reg fill helper, register accessors for return value/frame pointer/IP, `ftrace_graph_func()`, `this_cpu_*ftrace*()`, OOL stub structures, direct-call support via `arch_ftrace_set_direct_caller()`.
- Dependencies/integration: hooks into generic ftrace, `pt_regs`, `ftrace_regs`, PACA for PPC64 enable bits, and module trampolines.
- Risks/study notes: many behaviors are config-specific (`WITH_ARGS`, `WITH_REGS`, `OUT_OF_LINE`, `DIRECT_CALLS`). Syscall symbol matching is PowerPC-specific and intentionally aliases `sys_` with `ppc_`, `ppc32_`, `ppc64_`.

## `sources/bpf-next/arch/powerpc/include/asm/futex.h`
- Purpose: PowerPC futex atomic operation implementations against user memory.
- Important symbols: `__futex_atomic_op` inline asm template; `arch_futex_atomic_op_inuser()` supporting `SET/ADD/OR/ANDN/XOR`; `futex_atomic_cmpxchg_inatomic()`.
- Dependencies/integration: depends on `masked_user_access_begin()`, `user_access_end()`, exception tables, PowerPC reservation instructions `lwarx/stwcx.`, and atomic barrier macros from `asm/synch.h`.
- Risks/study notes: only 32-bit word futex operations are defined here. Fault handling is encoded via fixup sections returning `-EFAULT`; unsupported ops return `-ENOSYS`.

## `sources/bpf-next/arch/powerpc/include/asm/grackle.h`
- Purpose: declaration for MPC106 “Grackle” northbridge setup.
- Important symbols: `setup_grackle(struct pci_controller *hose)`.
- Dependencies/integration: depends on PCI host bridge infrastructure.
- Risks/study notes: pure declaration header; any behavior is hidden in implementation.

## `sources/bpf-next/arch/powerpc/include/asm/guest-state-buffer.h`
- Purpose: serialization/deserialization framework for PAPR guest state buffers used by guest-management hypercalls.
- Important symbols: large Guest State ID namespace `KVMPPC_GSID_*`; element-class/type/flag enums; serialized structs `kvmppc_gs_header` and `kvmppc_gs_elem`; container types `kvmppc_gs_buff`, `kvmppc_gs_bitmap`, `kvmppc_gs_parser`, `kvmppc_gs_msg`, `kvmppc_gs_msg_ops`; extensive helpers for buffer reset/iteration, typed put/get, bitmap iteration, parser lookup, and send/receive flows.
- Dependencies/integration: depends on hypercall/plpar wrappers, endian helpers, `bitmap_*`, physical address conversion `__pa`, VSX-specific vector layout offsets, and send/recv helpers `kvmppc_gsb_send()` / `kvmppc_gsb_recv()`.
- Risks/study notes: this is an ABI-heavy header. ID ranges are manually partitioned and many helper masks/sizes derive from `kvmppc_gsid_*` metadata functions; serialization correctness depends on those hidden implementations. `kvmppc_gse_get_vector128()` warns on size mismatch but still continues, so callers must treat malformed buffers carefully.

## `sources/bpf-next/arch/powerpc/include/asm/hardirq.h`
- Purpose: per-CPU IRQ accounting declarations for PowerPC.
- Important symbols: `irq_cpustat_t` fields for softirq pending and platform-specific interrupt counters, `DECLARE_PER_CPU_SHARED_ALIGNED(irq_stat)`, `ack_bad_irq()`, `arch_irq_stat_cpu()`.
- Dependencies/integration: plugs into generic hardirq accounting via `__ARCH_IRQ_STAT` and `__ARCH_IRQ_EXIT_IRQS_DISABLED`.
- Risks/study notes: counter composition is config-dependent (`PPC_WATCHDOG`, `PPC_DOORBELL`), so readers must not assume stable layout across builds.

## `sources/bpf-next/arch/powerpc/include/asm/head-64.h`
- Purpose: assembler macros for 64-bit early boot section layout, especially fixed-location head sections and exception vectors.
- Important symbols: section helpers `define_ftsec`, `OPEN_FIXED_SECTION`, `OPEN_TEXT_SECTION`, `ZERO_FIXED_SECTION`, `FIXED_SECTION_ENTRY_BEGIN[_LOCATION]`, `FIXED_SECTION_ENTRY_END_LOCATION`, `DEFINE_FIXED_SYMBOL`, `ABS_ADDR`.
- Dependencies/integration: depends on linker script coordination and `arch/powerpc/kernel/vmlinux.lds.S`; optional `CONFIG_LD_HEAD_STUB_CATCH` creates a stub-catching section before `.text`.
- Risks/study notes: location math is enforced at assembly time with `.error`/`.abort`; this header is highly sensitive to linker-inserted stubs and exact section sizes.

## `sources/bpf-next/arch/powerpc/include/asm/heathrow.h`
- Purpose: register offsets and feature bits for Apple “Heathrow” I/O controller chips.
- Important symbols: offsets like `HEATHROW_FCR`, `HEATHROW_MBCR`, `HEATHROW_AUX_CNTL_REG`; feature bits `HRW_*`; default boot-enables `HRW_DEFAULTS`; GPIO `HRW_GPIO_MODEM_RESET`.
- Dependencies/integration: used by platform code managing media bay, IDE, SCC, sound, BMAC, and other Heathrow-controlled functions.
- Risks/study notes: several bits are marked undocumented or uncertain in comments, so hardware behavior may rely on empirical knowledge.

## `sources/bpf-next/arch/powerpc/include/asm/highmem.h`
- Purpose: highmem mapping definitions for PowerPC, including permanent kmap (`pkmap`) geometry and local-kmap hooks.
- Important symbols: `pkmap_page_table`, `PKMAP_ORDER`, `LAST_PKMAP`, `PKMAP_BASE`, `PKMAP_NR()`, `PKMAP_ADDR()`, `flush_cache_kmaps()`, `arch_kmap_local_*` hooks.
- Dependencies/integration: builds on fixmap layout from `asm/fixmap.h`, page-table helpers, and local TLB flushes.
- Risks/study notes: page-size configuration changes PKMAP sizing and alignment behavior significantly; 4K pages use PMD alignment, larger pages keep placement simpler.

## `sources/bpf-next/arch/powerpc/include/asm/hmi.h`
- Purpose: Hypervisor Maintenance Interrupt support declarations, especially for KVM HV thread coordination.
- Important symbols: `CORE_TB_RESYNC_REQ_BIT`, `MAX_SUBCORE_PER_CORE`, `struct sibling_subcore_state`, wait helpers `wait_for_subcore_guest_exit()` / `wait_for_tb_resync()`, `hmi_handle_debugtrig()`.
- Dependencies/integration: coordination helpers only exist with `CONFIG_KVM_BOOK3S_HV_POSSIBLE`; otherwise no-op stubs are provided.
- Risks/study notes: shared per-core state exists specifically to avoid timebase corruption during HMI handling.

## `sources/bpf-next/arch/powerpc/include/asm/hugetlb.h`
- Purpose: PowerPC hugepage architecture hooks and configuration surface.
- Important symbols: platform-specific includes for Book3S/e500/8xx, global `hugetlb_disabled`, `hugepages_supported()`, `hugetlbpage_init_defaultsize()`, `is_hugepage_only_range()`, `set_huge_pte_at()`, `huge_ptep_get_and_clear()`, `huge_ptep_clear_flush()`, `huge_ptep_set_access_flags()`.
- Dependencies/integration: depends on `HPAGE_SHIFT`, radix/hash MMU selection, hugetlb generic helpers, and `pte_update()` / `flush_hugetlb_page()`.
- Risks/study notes: hugepage-only range checks are meaningful only for PPC64 hash MMU when radix is off; other builds return 0.

## `sources/bpf-next/arch/powerpc/include/asm/hvcall.h`
- Purpose: main PowerPC hypervisor-call ABI header for pSeries and related facilities.
- Important symbols: hypervisor status codes `H_*`, long-busy range and `H_IS_LONG_BUSY()`, many flag bit definitions, enormous opcode list `H_*`, helper prototypes `plpar_hcall*()`, tracing hooks, MPP data structs, nested guest ABI `struct hv_guest_state` with `HV_GUEST_STATE_VERSION`, GPCI request structs, `get_longbusy_msecs()`.
- Dependencies/integration: central dependency for plpar wrappers, hcall tracing, nested HV/KVM, guest state interfaces, SCM/PKS/interrupt controller features, and performance counter hcalls.
- Risks/study notes: this file is ABI-critical. `struct hv_guest_state` explicitly requires append-only growth with versioned size calculation. Many flags encode bit numbers from MSB downward, so mistakes in shifts are costly.

## `sources/bpf-next/arch/powerpc/include/asm/hvconsole.h`
- Purpose: HVC-over-hypervisor console declarations for pSeries VIO consoles.
- Important symbols: transfer limits `MAX_VIO_PUT_CHARS` and `SIZE_VIO_GET_CHARS`, `hvc_get_chars()`, `hvc_put_chars()`, `hvc_vio_init_early()`.
- Dependencies/integration: integrates with the generic hvc console layer and VIO firmware semantics.
- Risks/study notes: firmware only handles up to 16 bytes per call, so higher layers must chunk I/O.

## `sources/bpf-next/arch/powerpc/include/asm/hvcserver.h`
- Purpose: server-side virtual I/O console partner/connection API.
- Important symbols: `HVCS_CLC_LENGTH`, `struct hvcs_partner_info`, `hvcs_free_partner_info()`, `hvcs_get_partner_info()`, `hvcs_register_connection()`, `hvcs_free_connection()`.
- Dependencies/integration: uses kernel linked lists to return partner info sets.
- Risks/study notes: partner info storage is caller-managed via list nodes and an external scratch buffer pointer in `hvcs_get_partner_info()`.

## `sources/bpf-next/arch/powerpc/include/asm/hvsi.h`
- Purpose: Hypervisor Virtual Serial Interface packet definitions and library-private state.
- Important symbols: packet type/verb constants, modem-control bits, packed structs `hvsi_header`, `hvsi_data`, `hvsi_control`, `hvsi_query`, `hvsi_query_response`; runtime state `struct hvsi_priv`; library entry points `hvsilib_*`.
- Dependencies/integration: couples hvc serial frontends to firmware get/put-char callbacks and tty state.
- Risks/study notes: packet structs are packed protocol ABI. `hvsi_priv` mixes protocol state, tty linkage, and transport callbacks, so it is the key runtime object to trace.

## `sources/bpf-next/arch/powerpc/include/asm/hw_breakpoint.h`
- Purpose: PowerPC Book3S hardware watchpoint/breakpoint definitions and PMU integration.
- Important symbols: `struct arch_hw_breakpoint`, type bits `HW_BRK_TYPE_*`, granularity constants `HW_BREAKPOINT_SIZE`, `DABR_MAX_LEN`, `DAWR_MAX_LEN`, `nr_wp_slots()`, helpers `wp_check_constraints()` / `wp_get_instr_detail()`, PMU ops declarations, `dawr_enabled()`, `set_dawr()`.
- Dependencies/integration: depends on CPU feature detection, debug/breakpoint SPR support, perf event infrastructure, and optional `CONFIG_PPC_DAWR`.
- Risks/study notes: type bits intentionally mirror DABR/DABRX low bits. Slot count depends on `CPU_FTR_DAWR1`, so multi-watchpoint behavior is CPU-specific.

## `sources/bpf-next/arch/powerpc/include/asm/hw_irq.h`
- Purpose: low-level interrupt enable/disable and soft-mask machinery for PowerPC, especially PPC64.
- Important symbols: PPC64 PACA flags `PACA_IRQ_*`, soft-mask states `IRQS_*`, hard enable/disable helpers `__hard_irq_enable()` / `__hard_irq_disable()`, PPC64 soft-mask accessors, `hard_irq_disable()`, lazy IRQ pending helpers, PMI pending helpers, `should_hard_irq_enable()`, `do_hard_irq_enable()`, `mtmsr_isync_irqsafe()`.
- Dependencies/integration: depends on MSR/SPR manipulation, PACA state, PMU policy (`power_pmu_wants_prompt_pmi()`), and trace IRQ flags. PPC32 falls back to raw MSR-based behavior.
- Risks/study notes: this header encodes subtle PPC64 soft-masking invariants. `irq_soft_mask_set()` warns if nonstandard masks omit `IRQS_DISABLED`, and `mtmsr_isync_irqsafe()` has special handling to avoid restoring `MSR_EE` incorrectly when soft-masked.

## `sources/bpf-next/arch/powerpc/include/asm/hydra.h`
- Purpose: memory-map and interrupt-source definitions for Apple “Hydra” Mac I/O.
- Important symbols: `struct Hydra` full register/device layout, global `Hydra` MMIO pointer, `HYDRA_FC_*` feature-control bits, `HYDRA_INT_*` interrupt source numbers.
- Dependencies/integration: used by Macintosh platform code interacting with DBDMA, SCC, SCSI, VIA, ADB, and OpenPIC blocks.
- Risks/study notes: struct layout is hardware-address-map documentation; padding fields are semantically significant for offsets.

## `sources/bpf-next/arch/powerpc/include/asm/i8259.h`
- Purpose: declarations for legacy i8259 PIC setup and IRQ retrieval.
- Important symbols: `i8259_init()`, `i8259_irq()`, `i8259_get_host()`.
- Dependencies/integration: uses OF device nodes and IRQ domain infrastructure.
- Risks/study notes: minimal declaration header; callers must supply the interrupt-acknowledge address to init.

## `sources/bpf-next/arch/powerpc/include/asm/ibmebus.h`
- Purpose: IBM PowerPC eBus driver model declarations.
- Important symbols: `ibmebus_bus_type`, `ibmebus_register_driver()`, `ibmebus_unregister_driver()`, `ibmebus_request_irq()`, `ibmebus_free_irq()`.
- Dependencies/integration: built on platform-driver, OF-device, and interrupt APIs; exposes an alternate bus integration path.
- Risks/study notes: IRQ request API uses an `ist` value directly rather than a Linux virq, which is an interface detail worth tracing in implementation.

## `sources/bpf-next/arch/powerpc/include/asm/icswx.h`
- Purpose: data structures and inline instruction wrapper for the PowerPC ICSWX coprocessor request path.
- Important symbols: CCB/CSB/DDE/CRB field masks and alignments, packed/aligned structs `coprocessor_completion_block`, `coprocessor_status_block`, `data_descriptor_entry`, `nx_fault_stamp`, `coprocessor_request_block`, CCW field masks, result bits `ICSWX_*`, inline `icswx()`.
- Dependencies/integration: depends on opcode macro `PPC_ICSWX`; comments note shared structure use with VAS-NX.
- Risks/study notes: alignments are strict and ABI-like (`CRB_ALIGN` 256 despite struct aligned 128 comment path). `icswx()` asserts `sizeof(*crb) == 128`, so structure drift is guarded.

## `sources/bpf-next/arch/powerpc/include/asm/idle.h`
- Purpose: pSeries idle-accounting helpers for PURR/SPURR and runlatch transitions.
- Important symbols: per-CPU counters `idle_spurr_cycles`, `idle_entry_*_snap`, snapshot/update helpers, `pseries_idle_prolog()`, `pseries_idle_epilog()`, `read_this_idle_purr()`, `read_this_idle_spurr()`.
- Dependencies/integration: depends on lppaca fields, PURR/SPURR SPR reads, and runlatch control; only present under `CONFIG_PPC_PSERIES`.
- Risks/study notes: read helpers mutate accounting if called from idle context, so they are not pure accessors.

## `sources/bpf-next/arch/powerpc/include/asm/imc-pmu.h`
- Purpose: definitions for in-memory counters (IMC) PMU support, including nest/core/thread/trace domains.
- Important symbols: DT compat strings, LDBAR masks and enable bits, control-block offsets, structs `imc_mem_info`, `imc_events`, `trace_imc_data`, `imc_pmu`, `imc_pmu_ref`, IMC type/domain enums, APIs `init_imc_pmu()`, `thread_imc_disable()`, `get_max_nest_dev()`, `unregister_thread_imc()`.
- Dependencies/integration: depends on perf, OF, IO, and OPAL; `imc_pmu.attr_groups` are laid out explicitly for sysfs attribute groups.
- Risks/study notes: trace IMC record format is fixed-width big-endian hardware data; masking macros like `IMC_TRACE_RECORD_VAL_HVPR()` interpret specific bits of trace records.

## `sources/bpf-next/arch/powerpc/include/asm/immap_cpm2.h`
- Purpose: comprehensive internal memory-map structs for CPM2-based SoCs.
- Important symbols: dozens of packed hardware register block typedefs (`sysconf_*`, `memctl_cpm2_t`, `sit_cpm2_t`, `pci_cpm2_t`, `intctl_cpm2_t`, `iop_cpm2_t`, `fcc_t`, `scc_t`, `usb_cpm2_t`, etc.), umbrella `cpm2_map_t`, global `cpm2_immr`.
- Dependencies/integration: low-level board/platform drivers use these structs as MMIO register maps.
- Risks/study notes: this file is essentially a hardware map database. Padding arrays preserve exact offsets; accidental reformatting or field-type changes would be dangerous.

## `sources/bpf-next/arch/powerpc/include/asm/inst.h`
- Purpose: PowerPC instruction value abstraction, including prefixed-instruction handling and safe fetch/copy helpers.
- Important symbols: `get_user_instr()` / `__get_user_instr()`, `ppc_inst_t` helpers `ppc_inst_val()`, `ppc_inst()`, `ppc_inst_prefix()`, `ppc_inst_prefixed()`, `ppc_inst_len()`, `ppc_inst_next()`, `ppc_inst_as_ulong()`, `ppc_inst_write()`, `copy_inst_from_kernel_nofault()`.
- Dependencies/integration: depends on opcode definitions, disassembly helpers, user-access macros, endian/layout differences between PPC32 and PPC64, and prefixed opcode `OP_PREFIX`.
- Risks/study notes: prefixed instructions are 8 bytes only on PPC64. `ppc_inst_as_ulong()` encodes endianness-sensitive packing, which matters for raw writes.

## `sources/bpf-next/arch/powerpc/include/asm/interrupt.h`
- Purpose: interrupt-vector constants plus the main architecture-side interrupt handler wrapper framework and entry/exit preparation logic.
- Important symbols: `INTERRUPT_*` vector constants, soft-mask debug macro `INT_SOFT_MASK_BUG_ON`, helpers `interrupt_enter_prepare()`, `interrupt_async_enter_prepare()`, `interrupt_nmi_enter_prepare()`, `interrupt_nmi_exit_prepare()`, wrapper-definition macros `DEFINE_INTERRUPT_HANDLER*`, many handler declarations, `interrupt_cond_local_irq_enable()`, syscall/exit prototypes.
- Dependencies/integration: deeply tied to `hw_irq.h`, PACA soft masking, KUAP, context tracking, ftrace, runlatch, nap handling, and restart/soft-mask tables.
- Risks/study notes: this is one of the most integration-heavy headers in the set. NMI entry has multiple special cases to avoid unsafe `nmi_enter()` in real mode or with certain memory layouts. The wrapper macros define the contract for all low-level handlers.

## `sources/bpf-next/arch/powerpc/include/asm/io-defs.h`
- Purpose: macro list used to generate PCI/PIO accessor declarations and wrappers.
- Important symbols: repeated `DEF_PCI_AC_RET` / `DEF_PCI_AC_NORET` invocations for `inb/inw/inl/outb/.../outsl`.
- Dependencies/integration: included multiple times by `io.h` with different macro definitions to emit struct fields and inline wrappers.
- Risks/study notes: pure metaprogramming header; any accessor set change must stay synchronized across its include sites.

## `sources/bpf-next/arch/powerpc/include/asm/io.h`
- Purpose: core PowerPC MMIO/PIO API, including low-level accessors, higher-level Linux I/O wrappers, indirect-PIO hook support, ioremap declarations, and address conversion helpers.
- Important symbols: base variables `_IO_BASE`, `_ISA_MEM_BASE`, `PCI_DRAM_OFFSET`, low-level `in_*` / `out_*` MMIO generators, stream ops `_ins*`/`_outs*`, `readb/readw/readl/...`, PIO accessors `inb/outb/...`, hook table `struct ppc_pci_io`, `ioremap*()`, `virt_to_phys()`, `phys_to_virt()`, PPC32 `virt_to_bus()/bus_to_virt()`, bit helpers `setbits*`, `clrsetbits*`.
- Dependencies/integration: depends on architecture barriers, endianness, EEH, optional indirect PIO, PCI ISA bridge state, generic IO header, and platform-specific ioremap backends.
- Risks/study notes: this is a foundational header with many config forks. MMIO accessors include `sync`/`isync` ordering and set pending MMIO writebacks. PPC32 PIO has machine-check recovery paths; PPC64 exposes separate real-mode raw accessors.

## `sources/bpf-next/arch/powerpc/include/asm/io_event_irq.h`
- Purpose: definitions for pSeries I/O event interrupt payloads and notification dispatch.
- Important symbols: IOEI type/subtype/scope constants, `PSERIES_IOEI_RPC_MAX_LEN`, `struct pseries_io_event`, notifier head `pseries_ioei_notifier_list`.
- Dependencies/integration: consumers subscribe through the atomic notifier chain and parse event records from platform event logs.
- Risks/study notes: payload struct includes a fixed 216-byte RPC data area; event subtype/scope decoding is entirely constant-driven.

## `sources/bpf-next/arch/powerpc/include/asm/iommu.h`
- Purpose: PowerPC IOMMU/TCE core type and API definitions for DMA mapping and VFIO-style table management.
- Important symbols: page-size macros, `struct iommu_table_ops`, `struct iommu_pool`, `struct iommu_table`, PPC64 group abstractions `struct iommu_table_group[_ops]`, helpers `get_iommu_order()`, DMA/IOMMU mapping APIs `ppc_iommu_map_sg()`, `iommu_alloc_coherent()`, `iommu_map_phys()`, table init/refcounting, VFIO-related param-check macros.
- Dependencies/integration: ties together device archdata, DMA API, PCI host bridges, platform-specific TCE ops, iommu_group/IOMMU API, and pSeries/dart/pasemi early init.
- Risks/study notes: the table/group split is important: groups model ownership and DMA windows, tables model concrete TCE storage. Userspace-visible TCE views (`it_userspace`) and exchange APIs are guarded by `CONFIG_IOMMU_API`.

## `sources/bpf-next/arch/powerpc/include/asm/ipic.h`
- Purpose: interface and register definitions for the Freescale IPIC interrupt controller.
- Important symbols: init flags `IPIC_SPREADMODE_*`, register offsets `IPIC_*`, enums `ipic_prio_grp` and `ipic_mcp_irq`, APIs `ipic_set_default_priority()`, `ipic_get_mcp_status()`, `ipic_clear_mcp_status()`, `ipic_init()`, `ipic_get_irq()`.
- Dependencies/integration: uses OF nodes and IRQ infrastructure; exposes both general IRQ dispatch and machine-check/pending status helpers.
- Risks/study notes: spread-mode init flags imply policy decisions are encoded at init time rather than per-IRQ.

## `sources/bpf-next/arch/powerpc/include/asm/irq.h`
- Purpose: top-level PowerPC IRQ declarations and per-CPU IRQ stack pointers.
- Important symbols: `ppc_n_lost_interrupts`, `NR_IRQS`, `NR_IRQS_LEGACY`, `virq_to_hw()`, optional BookE critical/debug/mcheck stacks, generic `hardirq_ctx` / `softirq_ctx`, `__do_IRQ()`, `irq_choose_cpu()`, optional backtrace trigger hook.
- Dependencies/integration: sits above IRQ domains/virqs and below low-level interrupt entry code.
- Risks/study notes: stack arrays are exposed as raw `void *`; correct per-CPU setup is assumed elsewhere.

## `sources/bpf-next/arch/powerpc/include/asm/irq_work.h`
- Purpose: PowerPC arch hook for irq_work capabilities.
- Important symbols: `arch_irq_work_has_interrupt()` always returns `true`.
- Dependencies/integration: plugs into generic irq_work infrastructure.
- Risks/study notes: no config branching here; architecture declares interrupt-driven irq_work support unconditionally.

## `sources/bpf-next/arch/powerpc/include/asm/irqflags.h`
- Purpose: thin include wrapper exposing PowerPC IRQ flag operations through `hw_irq.h`.
- Important symbols: none beyond inclusion of `asm/hw_irq.h`.
- Dependencies/integration: generic Linux IRQ flag code includes this to get `arch_local_irq_*` and related helpers.
- Risks/study notes: behavior is entirely delegated to `hw_irq.h`.

## `sources/bpf-next/arch/powerpc/include/asm/isa-bridge.h`
- Purpose: ISA bridge helper declarations, mainly for PPC64.
- Important symbols: `isa_bridge_find_early()`, `isa_bridge_init_non_pci()`, `isa_vaddr_is_ioport()`.
- Dependencies/integration: PPC64 helper checks addresses against `ISA_IO_BASE`/`ISA_IO_END`; PPC32 version is a stub returning 0.
- Risks/study notes: address classification is architecture-specific and build-specific; callers must not assume it exists on PPC32.

## `sources/bpf-next/arch/powerpc/include/asm/jump_label.h`
- Purpose: PowerPC static-key/jump-label implementation hooks.
- Important symbols: `JUMP_ENTRY_TYPE`, `JUMP_LABEL_NOP_SIZE`, inline asm helpers `arch_static_branch()` and `arch_static_branch_jump()`, assembler macro `ARCH_STATIC_BRANCH`.
- Dependencies/integration: reuses feature-fixup entry-width selection and emits entries into `__jump_table`.
- Risks/study notes: the key pointer recorded is `&((char *)key)[branch]`, matching generic static-key encoding; code patching depends on exact emitted entry layout.
