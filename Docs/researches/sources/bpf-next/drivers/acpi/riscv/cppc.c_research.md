# Research: sources/bpf-next/drivers/acpi/riscv/cppc.c

Source group: `group-001035-a7bb044cdb0c`
Grouped report: `Docs/researches/groups/group-001035-a7bb044cdb0c_research.md`

## `sources/bpf-next/drivers/acpi/riscv/cppc.c`
- Purpose: implements RISC-V FFH CPPC register access using the SBI CPPC extension or selected CSRs.
- Important symbols: `SBI_EXT_CPPC`, `cpc_read_ffh()`, `cpc_write_ffh()`, `cpc_ffh_supported()`, `sbi_cppc_init()`; FFH decoding uses `FFH_CPPC_TYPE()`, `FFH_CPPC_SBI_REG()`, and `FFH_CPPC_CSR_NUM()`.
- Dependencies: SBI version/extension probing, `smp_call_function_single()`, CSR accessors, and the generic ACPI CPPC FFH API.
- Integration role: arch backend for generic ACPI CPPC code on RISC-V.
- Risks: `cpc_ffh_supported()` always returns true even when the SBI CPPC extension is absent and CSR support is very limited; CSR access only supports `CSR_TIME` reads and rejects all writes.
- Study notes: SBI accesses are executed on the target CPU via IPI, and IRQ-disabled callers are rejected up front.
