## `sources/bpf-next/arch/alpha/kernel/err_marvel.c`
Purpose: Marvel/EV7 platform machine-check and system-event decoder, especially IO7 error collection, classification, printing, and acknowledgement.
Important symbols: `marvel_machine_check`, `marvel_process_logout_frame`, `marvel_process_io_error`, `marvel_find_io7_with_error`; many local `IO7__*` bitfield macros decode PAL logout subpackets and IO7 CSR state; `CONFIG_VERBOSE_MCHECK` gates almost all human-readable decoding.
Dependencies/integration: consumes EV7 logout data via `ev7_collect_logout_frame_subpackets`, walks live IO7 hardware via `marvel_next_io7`, acknowledges errors by writing IO7/POx CSRs, and falls back to `ev7_machine_check` for unknown vectors.
Risks/study notes: logic mixes PAL-provided subpackets with live hardware re-scan because the reported CPU may not own the failing IO7; the code intentionally dismisses a specific PCI-X bridge probing signature; many helpers are print-only, so non-verbose builds retain disposition logic but lose detailed diagnostics.

## `sources/bpf-next/arch/alpha/kernel/err_titan.c`
Purpose: Titan/Privateer system-error handling, parsing logout frames for CChip/PChip faults, emitting diagnostics, and registering Titan-specific annotated subpacket handlers.
Important symbols: `titan_machine_check`, `titan_process_logout_frame`, `titan_parse_c_misc`, `titan_parse_p_serror`, `titan_parse_p_perror`, `titan_parse_p_agperror`; `privateer_process_logout_frame` multiplexes EV6/Titan/environmental handling by PAL machine-check code.
Dependencies/integration: uses EV6 generic handlers (`ev6_machine_check`, `ev6_process_logout_frame`), dispatches converted interrupt sources with `titan_dispatch_irqs`, and registers annotation tables/subpacket handlers through CDL registration APIs.
Risks/study notes: the code explicitly dismisses some master-abort patterns caused by VGA/BIOS probing, so “error” does not always mean fatal; `status |= parse_result` depends on bitwise-compatible `MCHK_DISPOSITION_*` values, which is subtle and worth checking in shared headers.

## `sources/bpf-next/arch/alpha/kernel/es1888.c`
Purpose: one-shot init for the built-in ES1888 SB16-compatible sound chip on Alpha systems.
Important symbols: `es1888_init`; fixed I/O port sequences to set base address `0x220`, IRQ 5, and DMA channel 1.
Dependencies/integration: uses low-level `inb`/`outb` from Alpha I/O layer and is exposed via `proto.h` for board setup code.
Risks/study notes: entirely magic-number driven, with busy-wait polling on DSP status bits and no timeout handling; this is hardware bring-up code, not a general driver.

## `sources/bpf-next/arch/alpha/kernel/gct.c`
Purpose: recursive walker for GCT v6 firmware tree nodes with type/subtype-based callbacks.
Important symbols: `gct6_find_nodes`, `GCT_NODE_MAGIC`, `GCT_NODE_PTR`, `gct6_search_struct`.
Dependencies/integration: depends on GCT node/search structure definitions in `asm/gct.h`; callback dispatch is externalized via `wanted->callout`.
Risks/study notes: traversal order is sibling-first then child; validation is minimal beyond the root node magic, so malformed next/child links could recurse badly if firmware data is corrupt.

## `sources/bpf-next/arch/alpha/kernel/head.S`
Purpose: early Alpha kernel entry and a few PALcode-facing assembly stubs.
Important symbols: `__start` sets GP, current task pointer, initial stack, then calls `start_kernel`; `__smp_callin` performs PAL context switch for secondary CPUs; `cserve_ena`, `cserve_dis`, and `halt` wrap PAL calls.
Dependencies/integration: relies on PAL instructions (`PAL_halt`, `PAL_swpctx`, `PAL_cserve`) and Alpha ABI conventions; `CONFIG_SMP` gates secondary-CPU path.
Risks/study notes: very early boot assumptions are fixed and architecture-specific; the SRM interrupt-control helpers exist specifically because some PALcode manages masking itself.

## `sources/bpf-next/arch/alpha/kernel/io.c`
Purpose: Alpha out-of-line MMIO/PIO accessors, repeated I/O helpers, and generic memcpy/memset over I/O memory.
Important symbols: `ioread*/iowrite*`, `read*/write*`, `__raw_*`, `inb/outb`, `ioread*_rep`, `iowrite*_rep`, `memcpy_fromio`, `memcpy_toio`, `_memset_c_io`, `ioport_map`.
Dependencies/integration: all accessors dispatch through machine-vector-selected backends via `IO_CONCAT(__IO_PREFIX, ...)`; exported broadly for drivers and console code.
Risks/study notes: ordering is explicit with `mb()` around normal and even “relaxed” accesses, reflecting Alpha’s weak memory ordering; `ioread64` stores into `unsigned int ret` before returning `u64`, which is a visible truncation risk in this implementation.

## `sources/bpf-next/arch/alpha/kernel/irq.c`
Purpose: generic Alpha IRQ bookkeeping and top-level device IRQ dispatch helper.
Important symbols: `irq_err_count`, per-CPU `irq_pmi_count`, `ack_bad_irq`, `irq_select_affinity`, `arch_show_interrupts`, `handle_irq`.
Dependencies/integration: uses generic Linux IRQ descriptors/chips; `handle_irq` wraps `generic_handle_irq_desc` with `irq_enter/irq_exit`.
Risks/study notes: invalid IRQ logging is rate-limited only by a small static `illegal_count`; SMP affinity selection is opt-out when a user affinity was set.

## `sources/bpf-next/arch/alpha/kernel/irq_alpha.c`
Purpose: Alpha interrupt exception entry, RTC/machine-check/device/perf demultiplexing, and common IRQ initialization.
Important symbols: `do_entInt`, `perf_irq`, `common_init_isa_dma`, `init_IRQ`, `process_mcheck_info`, `init_rtc_irq`.
Dependencies/integration: dispatches through `alpha_mv` machine vector hooks for machine checks and device interrupts; integrates with ptrace/audit register state through `set_irq_regs`.
Risks/study notes: interrupts are forcibly disabled on entry with no matching enable in this path due to PALcode/hardware issues noted in comments; performance IRQ handling is intentionally overridable by assigning `perf_irq`.

## `sources/bpf-next/arch/alpha/kernel/irq_i8259.c`
Purpose: legacy 8259A PIC support plus ISA interrupt entry helpers for platforms that use PIC-backed vectors.
Important symbols: `cached_irq_mask`, `i8259a_enable_irq`, `i8259a_disable_irq`, `i8259a_mask_and_ack_irq`, `init_i8259a_irqs`, `isa_device_interrupt`, `isa_no_iack_sc_device_interrupt`.
Dependencies/integration: installs `i8259a_irq_type` with generic IRQ core; platform-specific `IACK_SC` selection comes from core-logic config macros.
Risks/study notes: mask semantics are inverted here (`1` means disabled); non-IACK path reads PIC ISR state directly and iterates pending bits, which assumes low probability of simultaneous device interrupts.

## `sources/bpf-next/arch/alpha/kernel/irq_impl.h`
Purpose: local header tying Alpha kernel IRQ implementation files together.
Important symbols: `RTC_IRQ`, declarations for ISA/SRM/PYXIS interrupt handlers, i8259 helpers, and `handle_irq`.
Dependencies/integration: consumed by multiple `irq_*.c` files and `irq_alpha.c`.
Risks/study notes: small but central; it encodes the split between platform interrupt front-ends and the shared `handle_irq` backend.

## `sources/bpf-next/arch/alpha/kernel/irq_pyxis.c`
Purpose: PYXIS/CIA-family interrupt controller support for PCI interrupts beyond the ISA cascade.
Important symbols: `cached_irq_mask`, `pyxis_update_irq_hw`, `pyxis_enable_irq`, `pyxis_disable_irq`, `pyxis_mask_and_ack_irq`, `pyxis_device_interrupt`, `init_pyxis_irqs`.
Dependencies/integration: writes PYXIS interrupt mask/request MMIO registers and chains ISA interrupts through `isa_device_interrupt` when bit 7 is set.
Risks/study notes: unlike i8259, mask bits are true-for-enabled here; ack sequence depends on ordered writes and explicit barriers.

## `sources/bpf-next/arch/alpha/kernel/irq_srm.c`
Purpose: interrupt masking/unmasking via SRM console PAL services on systems where SRM owns interrupt control.
Important symbols: `srm_irq_lock`, `srm_enable_irq`, `srm_disable_irq`, `init_srm_irqs`, `srm_device_interrupt`.
Dependencies/integration: uses `cserve_ena`/`cserve_dis` assembly stubs from `head.S`; installs a simple level IRQ chip for vectors starting at 16.
Risks/study notes: spinlock exists because PALcode SMP safety is uncertain; vector-to-IRQ translation in `srm_device_interrupt` is a fixed arithmetic decode.

## `sources/bpf-next/arch/alpha/kernel/machvec_impl.h`
Purpose: macro machinery for constructing Alpha machine vectors and wiring platform-specific I/O/MMU hooks.
Important symbols: `IO_LITE`, `IO`, `DO_*_IO`, `DO_*_MMU`, `ALIAS_MV`, `__initmv`; fake HAE addresses for platforms without real HAE.
Dependencies/integration: consumed by machine-vector definition files elsewhere; bridges generic kernel builds and single-platform builds with different section/alias behavior.
Risks/study notes: this file encodes many compile-time platform contracts; `ALIAS_MV` uses inline assembly aliasing rather than C alias attributes in non-generic builds.

## `sources/bpf-next/arch/alpha/kernel/module.c`
Purpose: Alpha ELF module relocation support, especially GOT sizing and relocation application.
Important symbols: `struct got_entry`, `module_frob_arch_sections`, `process_reloc_for_got`, `apply_relocate_add`.
Dependencies/integration: works on ELF64 Alpha relocations (`R_ALPHA_*`), mutates the `.got` section header before final layout, and uses `me->arch.gotsecindex`.
Risks/study notes: clever but non-obvious trick stores GOT offset inside high unused bits of `r_info`; relocation code handles Alpha-specific GP-relative forms and explicitly rejects overflow/unknown relocation types.

## `sources/bpf-next/arch/alpha/kernel/osf_sys.c`
Purpose: compatibility layer for OSF/1/Digital UNIX syscalls, structure translations, ABI quirks, and legacy semantics.
Important symbols: many `SYSCALL_DEFINE*` entries including `osf_brk`, `osf_getdirentries`, `osf_mmap`, `osf_mount`, `osf_getsysinfo`, `osf_setsysinfo`, `osf_select`, `osf_wait4`, `alpha_pipe`, `sethae`; translation structs such as `osf_stat`, `osf_statfs`, `timeval32`, `rusage32`, `timex32`.
Dependencies/integration: bridges Linux VFS, mm, signal, time, UTS, and FP-control internals to OSF ABI expectations; touches Alpha-specific thread/FPU state and syscall return registers.
Risks/study notes: large surface with many ABI conversions and user-copy paths; comments explicitly note guesswork or partial support in several areas (`set_program_attributes`, property lists, mount translations), so behavioral mismatches are a real concern.

## `sources/bpf-next/arch/alpha/kernel/pc873xx.c`
Purpose: probe and minimally configure National Semiconductor PC873xx Super I/O chips.
Important symbols: `pc873xx_probe`, `pc873xx_get_base`, `pc873xx_get_model`, `pc873xx_enable_epp19`, `pc873xx_enable_ide`; static probe list and model table.
Dependencies/integration: uses I/O port access plus register definitions from `pc873xx.h`; reserves probe I/O regions with `request_region`.
Risks/study notes: model detection is simple SID-pattern matching; `pc873xx_write` disables local IRQs and double-writes data because hardware requires it.

## `sources/bpf-next/arch/alpha/kernel/pc873xx.h`
Purpose: register and model constants plus function declarations for PC873xx support.
Important symbols: `REG_*` control-register offsets, `PC87303`..`PC87334` model IDs, probe/config API declarations.
Dependencies/integration: paired directly with `pc873xx.c`.
Risks/study notes: `PC87312` is defined but not identified in the visible probe logic, which is worth checking elsewhere if support is expected.

## `sources/bpf-next/arch/alpha/kernel/pci-sysfs.c`
Purpose: Alpha-specific sysfs mmap support for PCI BARs and legacy PCI I/O/memory resources, including sparse-vs-dense address-space handling.
Important symbols: `hose_mmap_page_range`, `pci_mmap_resource`, `pci_create_resource_files`, `pci_mmap_legacy_page_range`, `pci_adjust_legacy_attr`, `pci_legacy_read`, `pci_legacy_write`.
Dependencies/integration: depends on `struct pci_controller` hose fields (`sparse_*_base`, `dense_*_base`) and generic PCI sysfs/resource infrastructure.
Risks/study notes: sparse mappings scale apparent size/addressing by `<< 5`; `pci_legacy_write` visibly calls `outb/outw/outl(port, val)` even though the local `out*` wrappers take `(value, port)`, which is a source-visible correctness risk.

## `sources/bpf-next/arch/alpha/kernel/pci.c`
Purpose: Alpha PCI core setup, hose enumeration, resource alignment, quirks, SRM-state save/restore, and `pciconfig_iobase`.
Important symbols: global hose list (`hose_head`, `pci_isa_hose`), `pcibios_align_resource`, `common_init_pci`, `alloc_pci_controller`, `pcibios_fixup_bus`, `pcibios_set_master`, `pci_restore_srm_config`.
Dependencies/integration: works through machine-vector PCI ops/IRQ mapping, Linux PCI host-bridge APIs, and Alpha DMA window globals such as `__direct_map_base`.
Risks/study notes: resource alignment contains Alpha sparse-space alias avoidance rules; Cypress quirk can shrink direct-map or SG DMA windows to avoid BIOS ROM overlap; SRM config preservation is compile-time/firmware dependent.

## `sources/bpf-next/arch/alpha/kernel/pci_impl.h`
Purpose: shared Alpha PCI internals header for address-space defaults, hose/IOMMU declarations, and SRM-restore feature gating.
Important symbols: default IO/mem base macros, `COMMON_TABLE_LOOKUP`, `struct pci_iommu_arena`, `ALPHA_RESTORE_SRM_SETUP` logic, hose globals, IOMMU API declarations.
Dependencies/integration: included by PCI and process/shutdown code; captures platform-level assumptions about sparse windows and ISA/bridge behavior.
Risks/study notes: many constants are policy, not just definition; comments explain historical hardware hazards that shape allocation strategy.

## `sources/bpf-next/arch/alpha/kernel/pci_iommu.c`
Purpose: Alpha DMA mapping backend using direct-map windows, optional DAC, and software-managed SG/IOMMU arenas.
Important symbols: `struct pci_iommu_arena` helpers (`iommu_arena_new*`, `iommu_arena_alloc/free/find_pages`), `pci_map_single_1`, `alpha_pci_map_phys`, `alpha_pci_unmap_phys`, `alpha_pci_map_sg`, `alpha_pci_supported`, exported `alpha_pci_ops`.
Dependencies/integration: relies on machine-vector TBI hook `alpha_mv.mv_pci_tbi`, hose SG arenas (`sg_pci`, `sg_isa`), Linux DMA-map framework, and Alpha direct-map globals.
Risks/study notes: allocator uses `IOMMU_INVALID_PTE`/`IOMMU_RESERVED_PTE` sentinels and flush-on-wrap behavior; direct-map, DAC, and SG fallbacks are layered carefully; `alpha_pci_free_coherent` dereferences `&pdev->dev` after `alpha_gendev_to_pci`, which is a visible null-risk if that helper returns `NULL`.

## `sources/bpf-next/arch/alpha/kernel/perf_event.c`
Purpose: Alpha hardware PMU support for EV67-and-later CPUs, exposing perf events through `perf_event`.
Important symbols: `alpha_pmu_t`, per-CPU `cpu_hw_events`, EV67 event mappings/constraint checker, `alpha_pmu_add/del/start/stop/read`, `alpha_perf_event_irq_handler`, `init_hw_perf_events`.
Dependencies/integration: uses PAL `wrperfmon`, Alpha HWRPB CPU type discovery, Linux perf core, and hooks into the generic Alpha performance interrupt path via `perf_irq`.
Risks/study notes: only a narrow event set is supported; pairing/placement constraints between counters are explicit and non-trivial; overflow accounting is software-heavy because Alpha PMCs do not provide the usual spare guard bits other ports use.

## `sources/bpf-next/arch/alpha/kernel/process.c`
Purpose: Alpha process/thread lifecycle support, shutdown/restart/halt flow, register dumping, thread startup/copy, and ELF core register export.
Important symbols: `machine_restart`, `machine_halt`, `machine_power_off`, `common_shutdown_1`, `start_thread`, `flush_thread`, `copy_thread`, `dump_elf_thread`, `__get_wchan`.
Dependencies/integration: touches HWRPB per-CPU flags, SRM teardown/restore (`pci_restore_srm_config`, `srm_paging_stop`, `set_hae`), Alpha FPU/TLS state, and low-level fork return stubs.
Risks/study notes: shutdown behavior differs sharply between SRM and non-SRM boot paths; `copy_thread` preserves Alpha/OSF-specific fork return conventions through `r20`; `__get_wchan` relies on stack-layout assumptions documented in comments.

## `sources/bpf-next/arch/alpha/kernel/proto.h`
Purpose: cross-file prototype hub for `arch/alpha/kernel`, plus a few local typedefs and helper macros.
Important symbols: platform init/machine-check prototypes, console/SMP/time helpers, PAL/entry assembly stubs, `__alpha_remap_area_pages`, and `mcheck_expected/taken/extra` macros.
Dependencies/integration: included throughout this directory; bridges C files to assembly entry points and core-logic implementations.
Risks/study notes: this header exposes many platform contracts, so signature drift would be costly; it also centralizes non-SMP fallback storage for machine-check bookkeeping.

## `sources/bpf-next/arch/alpha/kernel/ptrace.c`
Purpose: Alpha ptrace backend including register access, software single-step via breakpoints, regset support, and syscall-trace hooks.
Important symbols: `get_reg_addr`, `get_reg`, `put_reg`, `ptrace_set_bpt`, `ptrace_cancel_bpt`, `arch_ptrace`, `syscall_trace_enter`, `syscall_trace_leave`; `BREAKINST` is `call_pal bpt`.
Dependencies/integration: knows Alpha kernel stack layout (`pt_regs` + `switch_stack`), uses `access_process_vm`/`ptrace_access_vm`, and integrates with audit/seccomp/syscall helpers.
Risks/study notes: register numbering is Alpha-specific, with special cases for SP, FPCR, and UNIQUE; single-step is implemented by patching next PC targets, including branches/jumps, so restoring state correctly is critical.

## `sources/bpf-next/arch/alpha/kernel/rtc.c`
Purpose: Alpha RTC support built around CMOS/MC146818, with configurable or auto-detected non-1900 epochs and optional boot-CPU-only access.
Important symbols: `rtc_epoch`, `specifiy_epoch`, `init_rtc_epoch`, `alpha_rtc_read_time`, `alpha_rtc_set_time`, `alpha_rtc_ioctl`, `alpha_rtc_init`; `remote_*` wrappers exist for SMP platforms with `rtc_boot_cpu_only`.
Dependencies/integration: uses `mc146818_get_time/set_time`, registers a `rtc-alpha` platform device plus `rtc_class_ops`, and optionally marshals operations to `boot_cpuid` via `smp_call_function_single`.
Risks/study notes: epoch handling is the main Alpha-specific behavior here; remote RTC mode exists because some platforms require CMOS access only from the boot CPU; the command-line parser function is misspelled `specifiy_epoch` but wired correctly via `__setup`.
