# Research: sources/bpf-next/arch/x86/platform/intel-mid/intel-mid.c

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/platform/intel-mid/intel-mid.c`
Early x86 platform override for Intel MID: rewires `x86_init`, disables legacy BIOS/MP probing, selects LAPIC-only timers, installs MID-specific power-off/reboot hooks, and enables dummy regulators via `regulator_has_full_constraints()`. Dependencies are x86 init tables, APIC/IRQ plumbing, ACPI reduced-hardware behavior, and SCU IPC; integration happens very early through `x86_intel_mid_early_setup()`. Risk is high coupling to boot CPU model/family and platform firmware expectations.
