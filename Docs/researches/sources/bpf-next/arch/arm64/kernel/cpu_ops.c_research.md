# Research: sources/bpf-next/arch/arm64/kernel/cpu_ops.c

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/kernel/cpu_ops.c`
Purpose: selects and stores per-CPU bring-up operations based on DT `enable-method` or ACPI enable method.

Important symbols/configuration: static `cpu_ops[]`, supported-op tables for DT vs ACPI, `cpu_get_ops()`, `cpu_read_enable_method()`, `init_cpu_ops()`, `get_cpu_ops()`.

Dependencies/integration: bridges firmware description (`of_get_cpu_node`, `acpi_get_enable_method`) to concrete backends such as spin-table, PSCI, and ACPI parking protocol.

Risks/study notes: boot CPU is treated specially to suppress spurious warnings when firmware omits an enable method for CPU0. Unsupported method strings fail early with `-EOPNOTSUPP`, blocking secondary bring-up.
