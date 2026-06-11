# Research: sources/bpf-next/arch/riscv/include/asm/acpi.h

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/riscv/include/asm/acpi.h`
Purpose: RISC-V ACPI arch interface: CPU ID typing, ACPI map helpers, enable/disable helpers, MADT/RINTC helpers, ISA/CBO parsing hooks, and NUMA hook.

Important symbols/configuration: `phys_cpuid_t`, `PHYS_CPUID_INVALID`, `acpi_os_ioremap`, `disable_acpi()/enable_acpi()`, `cpu_physical_id(cpu)`, `acpi_has_cpu_in_madt()`, `acpi_init_rintc_map()`, `acpi_get_riscv_isa()`, `acpi_get_cbo_block_size()`, `acpi_map_cpus_to_nodes()`.

Dependencies/integration: compiled differently under `CONFIG_ACPI` / `CONFIG_ACPI_NUMA`; connects generic ACPI core to RISC-V hart IDs, MADT RINTC parsing, and cache-block-operation metadata.

Risks: ACPI state is controlled by globals; helper stubs return safe defaults when ACPI is disabled. Real behavior depends on implementation files not shown.

Study notes: this is the public contract for ACPI-RISC-V integration, not the parser implementation.
