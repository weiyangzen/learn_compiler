# Research: sources/bpf-next/arch/arm64/kernel/acpi_parking_protocol.c

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/kernel/acpi_parking_protocol.c`
Purpose: ACPI parking protocol implementation for secondary CPU bring-up.

Important symbols/configuration: mailbox structs, per-CPU `cpu_mailbox_entries`, setters/validators, and `acpi_parking_protocol_ops` with `cpu_init`, `cpu_prepare`, `cpu_boot`, `cpu_postboot`.

Dependencies/integration: wired into `cpu_ops.c`; uses `ioremap`, endian-stable mailbox writes, `secondary_entry`, and `arch_send_wakeup_ipi()`.

Risks/study notes: mailbox memory is mapped device-nGnRE even though spec prefers nGnRnE; comment argues the mismatch is harmless. Firmware must preset `cpu_id` to `~0U` and later clear `entry_point`; postboot warns if it does not.
