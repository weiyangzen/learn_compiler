# Research: sources/bpf-next/arch/x86/kernel/jailhouse.c

Source group: `group-000930-b41cee96495a`
Grouped report: `Docs/researches/groups/group-000930-b41cee96495a_research.md`

## `sources/bpf-next/arch/x86/kernel/jailhouse.c`
- Purpose: implements the x86 hypervisor descriptor and paravirt/platform initialization for Jailhouse non-root cells.
- Key symbols/config: `setup_data` parsing with versioned lengths `SETUP_DATA_V1_LEN`/`V2_LEN`; detection via `jailhouse_cpuid_base()` and `jailhouse_detect()`; platform hooks set in `jailhouse_init_platform()`; exported hypervisor descriptor `x86_hyper_jailhouse`.
- Dependencies/integration: consumes boot `setup_data`, early memremap, APIC/IOAPIC and MP-table registration helpers, PCI direct init, optional `CONFIG_SERIAL_8250` fixups, optional `CONFIG_X86_X2APIC`, and disables ACPI because non-root cells do not expose ACPI tables.
- Risks/study notes: strict version/length validation panics on unsupported setup data; restart is intentionally unsupported and halts; UART exposure depends on setup-data flags for v2+ and falls back to legacy IRQ assumptions for v1.
