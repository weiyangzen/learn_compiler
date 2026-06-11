# Research: sources/bpf-next/drivers/acpi/x86/Makefile

Source group: `group-001037-43761e4993bf`
Grouped report: `Docs/researches/groups/group-001037-43761e4993bf_research.md`

## `sources/bpf-next/drivers/acpi/x86/Makefile`
Purpose: Build composition for x86 ACPI helper code.

Important symbols/configuration: `acpi-x86.o` is built under `CONFIG_ACPI` from `apple.o`, `cmos_rtc.o`, optional `lpss.o` under `CONFIG_PCI`, `s2idle.o`, and `utils.o`. `blacklist.o` is separate and gated by `CONFIG_X86`.

Dependencies: Kbuild config layering means some x86 ACPI helpers are compiled into an ACPI aggregate object while the blacklist logic is independently tied to x86.

Integration role: Shows module/object boundaries: LPSS support is omitted without PCI, and the blacklist logic is not part of `acpi-x86.o`.

Risks: None in logic here; study implication is that symbol availability depends on both ACPI and PCI/X86 configs, not just source presence.

Study notes: Useful for mapping where exported helpers originate during link/debug work.
