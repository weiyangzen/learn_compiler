# Research: sources/bpf-next/arch/x86/kernel/apic/apic.c

Source group: `group-000922-b97fc59e5477`
Grouped report: `Docs/researches/groups/group-000922-b97fc59e5477_research.md`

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
