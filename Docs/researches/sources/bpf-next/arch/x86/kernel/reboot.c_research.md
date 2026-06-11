# Research: sources/bpf-next/arch/x86/kernel/reboot.c

Source group: `group-000931-b7b7fbdb50d4`
Grouped report: `Docs/researches/groups/group-000931-b7b7fbdb50d4_research.md`

## `sources/bpf-next/arch/x86/kernel/reboot.c`
- Purpose: x86 reboot/poweroff/halt/shutdown implementation, including reboot-method selection, DMI quirks, emergency restart sequencing, machine ops, and NMI-based CPU shootdown for crash/reboot.
- Important symbols/config: `machine_real_restart()`, `native_machine_emergency_restart()`, `native_machine_shutdown()`, `machine_ops`, `nmi_shootdown_cpus()`, `run_crash_ipi_callback()`, `crash_nmi_callback()`, reboot DMI table and setters (`set_acpi_reboot`, `set_bios_reboot`, `set_efi_reboot`, `set_pci_reboot`, `set_kbd_reboot`).
- Dependencies/integration: uses ACPI/EFI/tboot/PIC/APIC/HPET/IOMMU shutdown paths, real-mode trampoline code, KVM virtualization emergency disable, panic/crash NMI handler injection via `set_emergency_nmi_handler()`, and SMP stop callbacks.
- Risks: emergency paths run with minimal assumptions and cannot safely take normal locks; NMI shootdown is explicitly one-shot. Reboot-method fallback ordering is policy-critical and DMI overrides can change it globally.
- Study notes: there are two intertwined concerns here: selecting a reset mechanism, and forcibly quiescing the machine enough that the mechanism works.
