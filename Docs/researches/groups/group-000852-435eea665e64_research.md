## `sources/bpf-next/arch/powerpc/platforms/pseries/vas.c`
Implements the pseries VAS user API backend: hypervisor capability queries, window allocate/modify/deallocate HCALL wrappers, per-window fault IRQ handling, and DLPAR/migration-driven credit reconfiguration. Key integration points are `vops_pseries`, `vas_register_api_pseries()`, `pseries_vas_dlpar_cpu()`, and `vas_migration_handler()`; main risks are complex credit/list/migration concurrency and an apparent bad success-path check in `h_allocate_vas_window()` that tests `win->win_addr` before copying `retbuf[1]`.

## `sources/bpf-next/arch/powerpc/platforms/pseries/vas.h`
Defines the pseries-private VAS constants, migration actions, feature types, packed HV capability/window structs, runtime `vas_caps`, and `pseries_vas_window`. It is the ABI-sensitive glue between `vas.c`, sysfs helpers, and generic `asm/vas.h`; study the packed/aligned HV layouts and window status/credit accounting fields first.

## `sources/bpf-next/arch/powerpc/platforms/pseries/vio.c`
Provides the pseries VIO bus core, device registration, OF scanning, DMA/IOMMU setup, optional CMO entitlement accounting, and synchronous PFO `H_COP` support. Important symbols are `vio_bus_type`, `vio_register_device_node()`, the `vio_cmo_*` accounting path under `CONFIG_PPC_SMLPAR`, and `vio_h_cop_sync()`; risks include intricate entitlement bookkeeping, deliberate `BUG()`/`panic()` paths, and a suspicious timeout condition in `vio_h_cop_sync()` that appears to break while still before the deadline.

## `sources/bpf-next/arch/powerpc/platforms/pseries/vphn.c`
Decodes hypervisor VPHN associativity data from mixed 16/32-bit packed fields into the format used by `ibm,associativity`, with `hcall_vphn()` added only under `__KERNEL__`. It is intentionally dual-use code for kernel and selftests; the main study point is the encoding state machine in `vphn_unpack_associativity()`.

## `sources/bpf-next/arch/powerpc/purgatory/Makefile`
Builds the relocatable PowerPC kexec purgatory blob (`purgatory.ro`) from `trampoline_$(BITS).o`, then wraps it as `kexec-purgatory.o`. It explicitly strips profile-guided optimization flags because overlapping text sections break kexec’s expectations.

## `sources/bpf-next/arch/powerpc/purgatory/kexec-purgatory.S`
Exports the raw purgatory blob by `incbin`-ing `arch/powerpc/purgatory/purgatory.ro` into `.rodata` and publishing `kexec_purgatory` plus `kexec_purgatory_size`. This file is a thin binary-link wrapper, so path correctness and blob generation order are the main integration concerns.

## `sources/bpf-next/arch/powerpc/purgatory/trampoline_64.S`
Implements the 64-bit kexec trampoline/purgatory entry path, including fixed ABI offsets, optional backup copy, DT/OPAL/kernel pointer loading, run-at-load patching, and endian-correct final jump. The symbols `purgatory_start`, `run_at_load`, `kernel`, `dt_offset`, `opal_base`, `opal_entry`, and SHA placeholders are patch targets; risks are ABI fragility from `.org` offsets and the usual low-level MSR/endian handoff hazards.

## `sources/bpf-next/arch/powerpc/sysdev/6xx-suspend.S`
Implements standby entry/return for 6xx-style cores by programming `HID0_SLEEP`, marking `_TLF_SLEEPING`, enabling power-management bits in MSR, and spinning until wakeup resumes at `ret_from_standby`. It is pure architecture assembly with no abstraction layer, so correctness depends entirely on the exact register sequence.

## `sources/bpf-next/arch/powerpc/sysdev/Kconfig`
Defines low-level sysdev build switches such as `PPC4xx_PCI_EXPRESS`, `PPC_MSI_BITMAP`, `GE_FPGA`, and `FSL_CORENET_RCPM`, and pulls in the XICS/XIVE sub-Kconfigs. Its role is mostly selection plumbing, but these bools materially decide which platform backends in this directory exist at all.

## `sources/bpf-next/arch/powerpc/sysdev/Makefile`
Maps Kconfig symbols to sysdev objects and subdirectories, including suspend-only `6xx-suspend.o`, XICS/XIVE directories, and many Freescale platform backends. It is straightforward build routing, though the repeated `obj-$(CONFIG_MPIC)` assignments are worth checking when studying final object composition.

## `sources/bpf-next/arch/powerpc/sysdev/cpm2.c`
Contains CPM2 global management: IMMR mapping/reset, serialized `cpm_command()`, baud-rate generator setup, CPM clock routing, and pin mux/configuration. Important globals are `cpmp` and `cpm2_immr`; risks are MMIO polling with fixed loop bounds, large hard-coded clock maps, and heavy dependence on board-specific register semantics.

## `sources/bpf-next/arch/powerpc/sysdev/cpm2_pic.c`
Implements the CPM2 internal interrupt controller with hand-written IRQ-to-register/bit lookup tables, an `irq_chip`, and a linear irqdomain. The core integration points are `cpm2_get_irq()` and `cpm2_pic_init()`; correctness is dominated by the non-obvious mapping tables and sense-type programming rules.

## `sources/bpf-next/arch/powerpc/sysdev/cpm2_pic.h`
Small header exporting `cpm2_get_irq()` and `cpm2_pic_init()`. Its role is just to expose the CPM2 PIC entry points to board/platform setup code.

## `sources/bpf-next/arch/powerpc/sysdev/cpm_common.c`
Provides common CPM init, optional CPM early-debug UART output, and GPIO-chip support for CPM2/8xx style ports. The major visible integration points are `cpm_init()`, `udbg_init_cpm()`, and `cpm2_gpiochip_add32()`; risks are early-debug fixed mappings and the shadowed GPIO data register (`cpdata`) needing to stay coherent with hardware state.

## `sources/bpf-next/arch/powerpc/sysdev/cpm_gpio.c`
Registers a platform driver that turns OF-compatible CPM GPIO banks into gpiochips by dispatching to match-data helpers like `cpm1_gpiochip_add16()` or `cpm2_gpiochip_add32()`. It is a thin wrapper, so compatibility strings and helper selection are the main study points.

## `sources/bpf-next/arch/powerpc/sysdev/dart.h`
Defines U3/U4 DART register offsets, control bits, and DART table entry format (`DARTMAP_VALID`, `DARTMAP_RPNMASK`). This header is pure hardware ABI and is consumed directly by `dart_iommu.c`.

## `sources/bpf-next/arch/powerpc/sysdev/dart_iommu.c`
Implements the DART IOMMU for Apple/IBM U3/U4: table allocation, cache synchronization, TLB invalidation, IOMMU table ops, PCI DMA attachment, optional U4 bypass, and suspend restore. Key symbols are `dart_build()`, `dart_free()`, `dart_tlb_invalidate_*()`, and `iommu_init_early_dart()`; risks include hard panic paths on allocation/flush failures and chipset-specific bypass rules.

## `sources/bpf-next/arch/powerpc/sysdev/dcr-low.S`
Generates indirect DCR read/write entry tables for 1024 DCR numbers and exports `__mfdcr`/`__mtdcr`. It is compact but very hardware-specific assembly; out-of-range access intentionally traps and emits a BUG entry.

## `sources/bpf-next/arch/powerpc/sysdev/dcr.c`
Provides OF helpers to parse `dcr-reg` tuples and exports the shared `dcr_ind_lock`. The visible contract is simple, but failures return `0`, which can be ambiguous with a real base/length of zero.

## `sources/bpf-next/arch/powerpc/sysdev/ehv_pic.c`
Implements the ePAPR Embedded Hypervisor PIC with irqdomain mapping, IRQ type translation, CPU affinity updates, and a special direct-EOI path via per-CPU MPIC registers. Important symbols are `ehv_pic_get_irq()`, `ehv_pic_init()`, and the two irq chips; the design relies on hypervisor `ev_int_*` calls and global singleton state.

## `sources/bpf-next/arch/powerpc/sysdev/fsl_gtm.c`
Implements a shared Freescale GTM timer allocator and 16-bit timer API over OF-discovered timer blocks. Key entry points are `gtm_get_timer16()`, `gtm_set_timer16()`, `gtm_set_exact_timer16()`, `gtm_stop_timer16()`, and `fsl_gtm_init()`; study prescaler math and the CPM2-vs-non-CPM2 register differences.

## `sources/bpf-next/arch/powerpc/sysdev/fsl_lbc.c`
Provides Freescale Local Bus Controller core services: bank lookup, UPM discovery/pattern execution, controller probe/init, interrupt handling, and suspend register save/restore. Important symbols are `fsl_lbc_addr()`, `fsl_lbc_find()`, `fsl_upm_find()`, `fsl_upm_run_pattern()`, and `fsl_lbc_ctrl_probe()`; risks are the global singleton controller and mostly log-and-wake IRQ recovery behavior.

## `sources/bpf-next/arch/powerpc/sysdev/fsl_mpic_err.c`
Adds MPIC error-interrupt support by mapping a separate error-register block, creating error HW vectors, and cascading EISR bits into the main irqdomain. The core study points are `mpic_setup_error_int()`, `mpic_map_error_int()`, and `fsl_error_int_handler()`.

## `sources/bpf-next/arch/powerpc/sysdev/fsl_mpic_timer_wakeup.c`
Implements a sysfs-facing wakeup timer on top of the MPIC global timer API, exposing `timer_wakeup` to arm/disarm a wake-capable timer. It is a small global singleton with deferred cleanup via `free_work`; locking around timer replacement and IRQ wake enable/disable is the main integration detail.

## `sources/bpf-next/arch/powerpc/sysdev/fsl_msi.c`
Implements Freescale MSI support across MPIC/IPIC/VMPIC variants: irqdomain mapping, bitmap allocation, per-MSIR cascade handlers, message composition, and PCI hose hook installation. Important symbols are `fsl_setup_msi_irqs()`, `fsl_teardown_msi_irqs()`, `fsl_msi_cascade()`, and `fsl_of_msi_probe()`; risks include global multi-controller state, erratum-specific endian handling, and delicate cleanup across IRQs, mappings, and bitmaps.

## `sources/bpf-next/arch/powerpc/sysdev/fsl_msi.h`
Defines MSI geometry (`NR_MSI_REG_*`, `IRQS_PER_MSI_REG`), feature flags, and `struct fsl_msi`. It is the shared shape/ABI for the MSI driver and encodes several hardware assumptions directly.

## `sources/bpf-next/arch/powerpc/sysdev/fsl_pci.c`
This is the main Freescale PCI/PCIe host-bridge backend: early quirks, link detection, ATMU outbound/inbound window programming, DMA window setup, mcheck recovery, PME suspend hooks, and SoC-specific bridge probing. Key symbols include `setup_pci_atmu()`, `fsl_add_bridge()`, `mpc83xx_add_bridge()`, `fsl_pci_immrbar_base()`, and `fsl_pci_mcheck_exception()`; the dominant risks are dense SoC/version conditionals and correctness-sensitive address window math.

## `sources/bpf-next/arch/powerpc/sysdev/fsl_pci.h`
Defines PCI/PCIe block registers, inbound/outbound window structs, PM/link-state bits, and exported helper prototypes used by `fsl_pci.c`. It is hardware-layout heavy and should be read as the register contract for the implementation.

## `sources/bpf-next/arch/powerpc/sysdev/fsl_pmc.c`
Implements a minimal suspend backend for specific Freescale PMC blocks by setting `PMCSR_SLP` and waiting for it to clear on resume. Its visible integration is `suspend_set_ops(&pmc_suspend_ops)` from `pmc_probe()`, and it only validates `PM_SUSPEND_STANDBY`.

## `sources/bpf-next/arch/powerpc/sysdev/fsl_rcpm.c`
Provides QorIQ RCPM power-management operations for v1/v2 blocks: IRQ masking, CPU state entry/exit, CPU hot-unplug behavior, platform sleep/LPM20 entry, IP power gating, and time-base freeze. `fsl_rcpm_init()` selects `qoriq_pm_ops` from OF match data, so the main study focus is the split between v1 and v2 register semantics and CPU/thread mapping logic.

## `sources/bpf-next/arch/powerpc/sysdev/fsl_rio.c`
Implements Freescale RapidIO setup: local/remote config access through maintenance windows, inbound ATMU mapping, doorbell/port-write/RMU wiring, and per-port master-port registration. Important symbols are `fsl_rio_config_read()/write()`, `fsl_map_inb_mem()`, `fsl_rio_setup()`, and `fsl_rio_port_error_handler()`; risks are extensive global state (`rio_regs_win`, `rmu_regs_win`, `dbell`, `pw`), alignment-sensitive maintenance accesses, and partial failure unwinding across many resources.

## `sources/bpf-next/arch/powerpc/sysdev/fsl_rio.h`
Defines RapidIO private offsets, maintenance window size, ATMU register structs, doorbell/port-write state, and `struct rio_priv` plus external helper prototypes. It is the shared internal contract for the Freescale RapidIO implementation and relies on fixed hardware offsets throughout.
