# Research: sources/bpf-next/arch/x86/kernel/acpi/madt_wakeup.c

Source group: `group-000921-b97e6d183cc2`
Grouped report: `Docs/researches/groups/group-000921-b97e6d183cc2_research.md`

## `sources/bpf-next/arch/x86/kernel/acpi/madt_wakeup.c`
- Purpose: implements ACPI MADT multiprocessor wakeup support for secondary CPU bringup and BIOS-assisted CPU offlining.
- Important symbols/config: mailbox state `acpi_mp_wake_mailbox_paddr` / `acpi_mp_wake_mailbox`; reset setup `acpi_mp_setup_reset()`; callbacks `acpi_wakeup_cpu()`, `acpi_mp_play_dead()`, `acpi_mp_cpu_die()`; parser `acpi_parse_mp_wake()`.
- Dependencies: ACPI MADT MP wakeup subtable format, memblock page-table allocation, x86 identity mapping helpers, SMP/APIC callbacks, hotplug offlining controls.
- Integration role: wires firmware-provided MP wake mailbox/reset-vector data into `smp_ops` and `apic_update_callback()`, enabling ACPI-based secondary wakeup instead of legacy startup paths.
- Risks: shared firmware mailbox requires strict ordering via `smp_store_release()`/`READ_ONCE()`; versioned MADT entry sizes are manually validated; offlining is disabled when reset-vector support is absent or setup fails.
- Study notes: `acpi_parse_mp_wake()` is the main entry; version 1 adds reset-vector support needed for CPU offlining, while mailbox-only support is enough for wakeup.
