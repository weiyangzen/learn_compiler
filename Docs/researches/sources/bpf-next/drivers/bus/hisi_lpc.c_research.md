# Research: sources/bpf-next/drivers/bus/hisi_lpc.c

Source group: `group-001077-4c09f40a1199`
Grouped report: `Docs/researches/groups/group-001077-4c09f40a1199_research.md`

## `sources/bpf-next/drivers/bus/hisi_lpc.c`
- Purpose: Hisilicon LPC host controller driver providing indirect logical PIO access and child-device enumeration for OF and ACPI systems.
- Important symbols: `struct hisi_lpc_dev`, `wait_lpc_idle()`, `hisi_lpc_target_in/out()`, `hisi_lpc_comm_*()` logic_pio ops, ACPI helpers `hisi_lpc_acpi_probe()` and child fixups.
- Dependencies/integration: integrates with `logic_pio`, platform MMIO resources, OF child population, ACPI child enumeration, and platform-device creation for IPMI and 8250 UART children.
- Risks/study notes: all hardware accesses are serialized by `cycle_lock`, because multi-register programming plus status polling must be atomic. ACPI path includes firmware-specific fixups for bogus `0x3fff` end addresses. Stream-vs-single I/O behavior depends on `FG_INCRADDR_LPC`, which changes timeout expectations substantially.
