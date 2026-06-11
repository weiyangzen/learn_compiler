## `sources/bpf-next/arch/x86/kernel/apic/apic.c`
- Purpose: primary x86 local-APIC implementation. It owns LAPIC discovery, boot/secondary CPU setup, timer calibration and clockevent registration, interrupt delivery mode selection, x2APIC enable/disable policy, shutdown/suspend paths, and MSI destination encoding helpers.
- Important symbols/config:
  `boot_cpu_physical_apicid`, `boot_cpu_apic_version`, `apic_intr_mode`, `apic_is_disabled`, `apic_mmio_base`, `lapic_timer_period`, `lapic_clockevent`, `x2apic_mode`, `x2apic_state`, `virt_ext_dest_id`.
  Early params shape behavior: `lapic`, `apicpmtimer`, `nolapic`, `lapic_timer_c2_ok`, `noapictimer`, `nolapic_timer`, `apic`, `apic_extnmi`, `nox2apic`, `x2apic_phys`.
- Key flows:
  `setup_local_APIC()` programs SPIV/LVT/TPR and clears stale ISR state; `setup_boot_APIC_clock()` and `calibrate_APIC_clock()` initialize LAPIC timer; `apic_intr_mode_select()` and `apic_intr_mode_init()` decide PIC vs virtual-wire vs symmetric I/O; `enable_IR_x2apic()` coordinates IO-APIC save/mask, IRQ remapping, and x2APIC enable.
- Dependencies: clockevents/clockchips, ACPI PM timer, PIT/jiffies/TSC, IO-APIC support, IRQ remapping, CPU feature detection, DMI, Xen/hypervisor hooks, `struct apic` drivers from sibling files.
- Integration role: this is the policy hub that selects an APIC backend, maps LAPIC MMIO, exposes exported helpers such as `setup_APIC_eilvt()`, `lapic_update_tsc_freq()`, `x86_msi_msg_get_destid()`, and bridges LAPIC setup with vector, MSI, and IO-APIC layers.
- Risks/study notes: heavy feature- and platform-specific branching; timer calibration has multiple fallback paths and sanity checks; stale ISR/IRR cleanup is crash-kernel sensitive; x2APIC transitions are constrained by APIC ID width, interrupt remapping, and hypervisor extended-destination support.

## `sources/bpf-next/arch/x86/kernel/apic/apic_common.c`
- Purpose: shared helpers used by multiple APIC driver variants.
- Important symbols:
  `apic_default_calc_apicid()` returns physical APIC IDs from `per_cpu(x86_cpu_to_apicid)`;
  `apic_flat_calc_apicid()` builds flat logical destination masks;
  `default_cpu_present_to_apicid()` translates CPU-present indices to APIC IDs and is exported for KVM;
  `default_init_apic_ldr()` programs DFR/LDR for flat logical mode.
- Dependencies: per-CPU APIC ID mappings, `apic_read()/apic_write()`, LAPIC register definitions.
- Integration role: common callback implementations plugged into `struct apic` instances in `probe_32.c`, `apic_flat_64.c`, `apic_noop.c`, `x2apic_phys.c`, `x2apic_savic.c`, and `apic_numachip.c`.
- Risks/study notes: `apic_flat_calc_apicid()` assumes a logical flat model and is only valid for drivers using logical destination mode; `default_init_apic_ldr()` directly mutates LDR/DFR, so it is specific to xAPIC-style logical routing.

## `sources/bpf-next/arch/x86/kernel/apic/apic_flat_64.c`
- Purpose: default x86-64 “physical flat” APIC driver using MMIO LAPIC access and physical destinations.
- Important symbols:
  `apic_physflat` defines `struct apic` callbacks;
  `physflat_get_apic_id()` extracts bits 24..31 from LAPIC ID register;
  exported global `apic` initially points to this driver.
- Dependencies: common APIC helpers (`default_cpu_present_to_apicid`, `apic_default_calc_apicid`) and low-level native MMIO callbacks (`native_apic_mem_*`, `native_apic_icr_*`).
- Integration role: baseline APIC backend until another driver is selected by probe/OEM checks; supplies physical-mode IPI routing and MMIO LAPIC access for 64-bit systems.
- Risks/study notes: `probe()` and MADT OEM check always return true, so driver ordering matters; max APIC ID is capped at `0xFE`, unlike x2APIC/Numachip drivers.

## `sources/bpf-next/arch/x86/kernel/apic/apic_noop.c`
- Purpose: fallback/no-op APIC driver used when APIC is disabled or intentionally replaced with inert callbacks.
- Important symbols:
  `apic_noop` implements empty IPI operations, zero/false register accessors, and warning reads/writes;
  `noop_apic_read()` / `noop_apic_write()` `WARN_ON_ONCE()` if APIC should have been active.
- Dependencies: `default_cpu_present_to_apicid`, `apic_flat_calc_apicid`, `boot_cpu_has()`, `apic_is_disabled`.
- Integration role: installed by `apic_disable()` in `apic.c` so higher layers can keep calling APIC wrappers without null checks.
- Risks/study notes: intentionally masks failures by returning zeros; comments already flag this as legacy “gunk,” so callers relying on real APIC semantics can fail silently outside the warning sites.

## `sources/bpf-next/arch/x86/kernel/apic/apic_numachip.c`
- Purpose: APIC drivers for Numascale NumaConnect/NumaConnect2 systems, including custom cross-node IPI delivery and CPU topology fixups.
- Important symbols:
  `numachip_system`, `apic_numachip1`, `apic_numachip2`, `numachip_apic_icr_write`;
  `numachip1_get_apic_id()` / `numachip2_get_apic_id()` derive wider APIC IDs from MSRs;
  `numachip_send_IPI_one()` chooses local LAPIC fast path vs external CSR-based routing;
  `numachip_system_init()` sets CSR mappings and hooks `x86_cpuinit.fixup_cpu_id` and `x86_init.pci.arch_init`.
- Dependencies: Numachip CSR/MMIO helpers, AMD-family MSRs, per-CPU APIC ID map, `struct apic` registration.
- Integration role: specialized APIC backend selected from MADT OEM IDs (`NUMASC/NCONNECT` and `NUMASC/NCONECT2`) and extends topology / PCI arch init for this hardware.
- Risks/study notes: APIC ID math differs between generation 1 and 2; external IPI writes bypass normal LAPIC ICR path for remote nodes; probe functions depend on prior driver selection or OEM check side effects.

## `sources/bpf-next/arch/x86/kernel/apic/hw_nmi.c`
- Purpose: small APIC-facing support layer for hardware NMI watchdog and NMI-triggered backtraces.
- Important symbols:
  `hw_nmi_get_sample_period()` computes perf/NMI watchdog period from `cpu_khz`;
  `arch_trigger_cpumask_backtrace()` sends `NMI_VECTOR` IPIs via `__apic_send_IPI_mask()`;
  `nmi_cpu_backtrace_handler()` is registered as an early local NMI handler.
- Dependencies: APIC IPI wrappers, NMI core registration APIs, kprobe/NOKPROBE handling.
- Integration role: ties APIC NMI delivery into lockup detection and emergency stack trace collection.
- Risks/study notes: backtrace support is conditional on `arch_trigger_cpumask_backtrace`; correctness depends on APIC NMI broadcast semantics and per-driver `nmi_to_offline_cpu` behavior elsewhere.

## `sources/bpf-next/arch/x86/kernel/apic/init.c`
- Purpose: initializes static-call trampolines for APIC operations and switches them when APIC drivers or overrides change.
- Important symbols:
  `DEFINE_APIC_CALL(...)` declares static-call slots for read/write/eoi/IPI/ICR/wakeup callbacks;
  `__x86_apic_override` stores boot-time callback overrides;
  `apic_setup_apic_calls()` initializes static calls and copies `eoi` into `native_eoi`;
  `apic_install_driver()` swaps `apic`, reapplies overrides, updates trampolines, and logs the routing backend.
- Dependencies: `struct apic`, static call infrastructure, x2APIC max-APIC-ID support.
- Integration role: dispatch layer that makes all APIC wrapper calls indirect-but-patched, avoiding repeated function-pointer dereferences in hot paths.
- Risks/study notes: correctness depends on every required callback being initialized before use; override restoration means installed drivers are not authoritative if early override state exists.

## `sources/bpf-next/arch/x86/kernel/apic/io_apic.c`
- Purpose: full IO-APIC subsystem: discovery, MMIO access, IRQ/GSI routing, irqdomain allocation, startup/ack/mask/unmask flows, timer routing quirks, save/restore, and hotplug registration.
- Important symbols/config:
  global topology/state: `ioapics[]`, `nr_ioapics`, `gsi_top`, `mp_irqs[]`, `mp_irq_entries`, `ioapic_is_disabled`, `ioapic_i8259`;
  per-IRQ state: `struct mp_chip_data` with `irq_2_pin`, cached RTE, polarity/trigger metadata, refcount;
  irq chips: `ioapic_chip`, `ioapic_ir_chip`, `lapic_chip`;
  irqdomain ops: `mp_ioapic_irqdomain_ops`.
- Key flows:
  `mp_register_ioapic()` validates/registers an IOAPIC and GSI range;
  `setup_IO_APIC()` creates irqdomains, sets IDs, syncs arbitration, maps pins, initializes traps, and runs timer probing;
  `ioapic_ack_level()` handles level-triggered EOIs and remote-IRR errata workarounds;
  `mp_irqdomain_alloc()/activate()` preconfigure and program RTEs from parent MSI/vector routing.
- Dependencies: local APIC/vector layer, IRQ core and hierarchical irqdomains, ACPI/MP tables, legacy PIC, interrupt remapping, memblock/fixmap mapping, PCI/MSI, timer/RTC code.
- Integration role: bridge from platform GSIs and legacy ISA/PCI wiring into Linux IRQ descriptors and vector/MSI routing. It is the main non-MSI external interrupt path on APIC systems.
- Risks/study notes: many BIOS/firmware workaround paths, especially timer routing and APIC ID conflicts; legacy IRQ sharing and ExtINT handling are fragile; remote-IRR clearing and migration logic are hardware-sensitive and easy to regress.

## `sources/bpf-next/arch/x86/kernel/apic/ipi.c`
- Purpose: common IPI send helpers and shorthand-broadcast policy.
- Important symbols:
  static key `apic_use_ipi_shorthand`;
  boot param `no_ipi_broadcast=`;
  `apic_smt_update()` toggles shorthand mode based on online CPUs and `cpus_booted_once_mask`;
  `apic_send_IPI_allbutself()`, `native_smp_send_reschedule()`, `native_send_call_func_*()`;
  low-level helpers `__default_send_IPI_shortcut()` and `__default_send_IPI_dest_field()`.
- Dependencies: APIC MMIO access, static keys, CPU masks, scheduler/call-function vectors, `io_apic.h` for stats/helpers.
- Integration role: standardizes physical/logical xAPIC IPI delivery used by APIC drivers and generic SMP code.
- Risks/study notes: NMI uses timeout-based ICR-idle waiting to avoid hangs; non-shorthand paths disable local IRQs around multi-write ICR sequences; shorthand optimization deliberately waits until all present CPUs have booted once.

## `sources/bpf-next/arch/x86/kernel/apic/local.h`
- Purpose: internal APIC-local header for shared declarations and small helpers.
- Important symbols:
  x2APIC declarations (`x2apic_get_apic_id()`, `x2apic_send_IPI_*()`, `x2apic_max_apicid`);
  static key declaration `apic_use_ipi_shorthand`;
  `__prepare_ICR()` encodes vector and delivery mode, treating `NMI_VECTOR` specially;
  x2APIC helper `__x2apic_send_IPI_dest()`;
  declarations for default IPI and wait-idle helpers.
- Dependencies: jump labels, `asm/apic.h`, IRQ vector definitions.
- Integration role: common glue consumed by nearly every file in this directory.
- Risks/study notes: `__prepare_ICR()` only distinguishes fixed vs NMI delivery, so callers needing other delivery modes must not use it blindly.

## `sources/bpf-next/arch/x86/kernel/apic/msi.c`
- Purpose: x86 MSI domain plumbing for PCI MSI/MSI-X and DMAR MSI, including affinity migration semantics and parent-domain integration.
- Important symbols:
  `x86_pci_msi_default_domain`;
  `msi_set_affinity()` with careful two-step retargeting for non-maskable/non-remapped MSIs;
  `x86_msi_prepare()` and `x86_init_dev_msi_info()` configure MSI allocation info and domain/chip behavior;
  `native_create_pci_msi_domain()` / `x86_create_pci_msi_domain()`;
  DMAR-specific `dmar_msi_controller`, `dmar_alloc_hwirq()`, `dmar_free_hwirq()`.
- Dependencies: IRQ/vector domain, APIC MSI message composer (`__irq_msi_compose_msg()`), IRQ remapping, DMAR/HPET/Xen hooks, PCI MSI framework.
- Integration role: connects top-level MSI domains to the x86 vector domain or remapping domains and ensures MSI messages reflect APIC destination/vector state.
- Risks/study notes: affinity updates are subtle because MSI address/data is non-atomic; code explicitly handles transient spurious interrupts and temporary local-vector redirection during migration.

## `sources/bpf-next/arch/x86/kernel/apic/probe_32.c`
- Purpose: 32-bit APIC driver selection and default logical-mode APIC backend.
- Important symbols:
  `apic_default` is the initial logical flat driver using MMIO xAPIC access and logical destination IPIs;
  `default_get_apic_id()` adapts APIC ID width based on APIC version / `X86_FEATURE_EXTD_APICID`;
  early param `apic=` can install a named driver before auto-probe;
  `x86_32_probe_apic()` scans `__apicdrivers` until one probes true.
- Dependencies: APIC driver table emitted by `apic_driver(...)`, logical IPI helpers, Xen headers, ACPI/IO-APIC context.
- Integration role: 32-bit entry point for APIC backend selection, parallel to `probe_64.c`.
- Risks/study notes: probe ordering is authoritative; if no driver matches, code panics; command-line selection happens before verbosity parsing reuses the same `apic` parameter.

## `sources/bpf-next/arch/x86/kernel/apic/probe_64.c`
- Purpose: 64-bit APIC driver probing and ACPI MADT OEM-based backend override.
- Important symbols:
  `x86_64_probe_apic()` first calls `enable_IR_x2apic()`, then scans registered APIC drivers for `probe()`;
  `default_acpi_madt_oem_check()` scans drivers for a matching `acpi_madt_oem_check()` and installs the first match.
- Dependencies: APIC driver registration array, x2APIC/interrupt-remapping setup from `apic.c`.
- Integration role: 64-bit driver-selection entry point; lets OEM IDs or x2APIC state replace the default physical-flat backend.
- Risks/study notes: driver order again matters; `enable_IR_x2apic()` can change the eventual candidate set by enabling x2APIC before probing.

## `sources/bpf-next/arch/x86/kernel/apic/vector.c`
- Purpose: local-APIC vector allocator and top-level x86 vector IRQ domain, including vector assignment, migration, reservation, cleanup, debug output, and legacy-vector bookkeeping.
- Important symbols:
  `struct apic_chip_data` holds `irq_cfg`, current/previous vector+CPU, move state, managed/reserved flags;
  global `x86_vector_domain`, `vector_lock`, `vector_matrix`, `vector_searchmask`;
  core helpers `assign_irq_vector*()`, `x86_vector_alloc_irqs()`, `x86_vector_activate()/deactivate()`, `irq_complete_move()`, `vector_schedule_cleanup()`.
- Dependencies: IRQ matrix allocator, per-CPU `vector_irq[]`, APIC destination calculator, IO-APIC and MSI layers, CPU hotplug, tracepoints.
- Integration role: this is the central bridge from Linux IRQ descriptors to concrete LAPIC vectors/destination APIC IDs. IO-APIC, MSI, HPET, and remapping domains all ultimately depend on it.
- Risks/study notes: migration is intentionally multi-stage and deferred-cleanup based; stale old vectors are tracked with `prev_vector`/`move_in_progress`; hotplug paths (`apic_force_complete_move()`, cleanup timers, managed IRQ reservations) are the highest-complexity areas.

## `sources/bpf-next/arch/x86/kernel/apic/x2apic_cluster.c`
- Purpose: x2APIC logical-cluster driver that collapses IPI broadcasts per cluster and maintains logical APIC IDs plus per-cluster CPU masks.
- Important symbols:
  `x86_cpu_to_logical_apicid`, per-CPU `ipi_mask`, per-CPU `cluster_masks`;
  `x2apic_send_IPI_mask*()` coalesces one IPI per cluster;
  `alloc_clustermask()`, `prefill_clustermask()`, `x2apic_prepare_cpu()`, `x2apic_dead_cpu()` manage cluster state through CPUHP.
- Dependencies: x2APIC MSR write path, CPU hotplug state machine, per-CPU APIC IDs, cpumasks.
- Integration role: alternative x2APIC backend for systems using logical cluster destinations instead of physical x2APIC routing.
- Risks/study notes: correctness depends on consistent cluster-mask sharing across present/possible CPUs; allocation is split between boot-time assumptions and post-boot hotplug repair paths.

## `sources/bpf-next/arch/x86/kernel/apic/x2apic_phys.c`
- Purpose: physical-destination x2APIC driver and policy for maximum APIC ID / physical-mode selection.
- Important symbols:
  global `x2apic_phys`, `x2apic_max_apicid`;
  early param `x2apic_phys`;
  `x2apic_set_max_apicid()` propagates addressability limits into the active driver;
  `x2apic_fadt_phys()` reads ACPI FADT requirement;
  `apic_x2apic_phys` provides MSR-based APIC access and physical IPI routing.
- Dependencies: ACPI FADT, per-CPU APIC IDs, x2APIC MSR helpers, common APIC callbacks.
- Integration role: main x2APIC backend when physical mode is required or selected; also receives max-APIC-ID constraints from interrupt-remapping setup.
- Risks/study notes: driver selection depends on both BIOS/x2APIC state and FADT/command-line policy; physical mode is necessary when logical cluster mode is not desired or not supported.

## `sources/bpf-next/arch/x86/kernel/apic/x2apic_savic.c`
- Purpose: Secure AVIC x2APIC backend for SEV-SNP guests, avoiding intercepted APIC MSR accesses by operating directly on per-vCPU APIC backing pages.
- Important symbols:
  per-CPU `savic_page`;
  `savic_read()` / `savic_write()` emulate register accesses with a mix of direct backing-page access and GHCB-mediated operations;
  `savic_icr_write()` synthesizes self/all/all-but-self/directed IPIs into backing-page state plus GHCB writes;
  `savic_eoi()` distinguishes edge vs level-triggered EOIs using APIC ISR/TMR bitmaps;
  `savic_setup()`/`savic_teardown()` register GPA and toggle `MSR_AMD64_SAVIC_CONTROL`.
- Dependencies: confidential-computing platform checks, SEV/ GHCB helpers, x2APIC definitions, per-CPU allocations, APIC bitmap helpers.
- Integration role: specialized APIC driver for SNP guests with Secure AVIC, overriding read/write/eoi/update_vector semantics while still fitting the common `struct apic` interface.
- Risks/study notes: register handling is offset-sensitive and explicitly validates alignment; some registers are hardware-accelerated, others require GHCB calls; failures terminate the guest via `sev_es_terminate()`, so this path is high-stakes and virtualization-specific.
