# Research: sources/bpf-next/arch/arm64/kernel/psci.c

Source group: `group-000733-15550d47eb07`
Grouped report: `Docs/researches/groups/group-000733-15550d47eb07_research.md`

## `sources/bpf-next/arch/arm64/kernel/psci.c`
Purpose: PSCI-backed `cpu_operations` implementation for SMP boot and hotplug. Key symbols: `cpu_psci_cpu_prepare()`, `cpu_psci_cpu_boot()`, hotplug helpers `cpu_disable/die/kill`, and exported `cpu_psci_ops`. Dependencies: `psci_ops`, CPU logical-to-physical mapping, `secondary_entry`, jiffies timing, and optional `affinity_info`. Integration: the standard arm64 firmware CPU bring-up/offline backend selected during setup. Risks/study notes: `cpu_kill` is polling-based and tolerant of `cpu_die` races; hot-unplug denial from Trusted OS is surfaced explicitly.
