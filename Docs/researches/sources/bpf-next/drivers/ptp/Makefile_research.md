# Research: sources/bpf-next/drivers/ptp/Makefile

Source group: `group-003113-d4e34b6b902b`
Grouped report: `Docs/researches/groups/group-003113-d4e34b6b902b_research.md`

## `sources/bpf-next/drivers/ptp/Makefile`
Purpose: object composition and per-config build mapping for the PTP subsystem.

Important symbols/configuration: `ptp-y` defines the core module composition; `ptp_kvm-*` selects arch-specific KVM sources; `obj-$(CONFIG_...)` lines map Kconfig symbols to driver objects.

Dependencies: directly coupled to `drivers/ptp/Kconfig`; assumes the core module aggregates `ptp_clock.o`, `ptp_chardev.o`, `ptp_sysfs.o`, and `ptp_vclock.o`.

Integration role: this is the mechanical link between configuration and final kernel objects/modules.

Risks: missing object additions here silently orphan source files from the build; `ptp_kvm` composition depends on architecture config and can change linked objects without a distinct top-level source.

Study notes: use this to confirm whether a source file is standalone, built into `ptp.o`, or conditionally aggregated.
