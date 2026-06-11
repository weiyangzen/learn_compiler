# Research: sources/bpf-next/drivers/acpi/arm64/ffh.c

Source group: `group-001030-cec6f67874fc`
Grouped report: `Docs/researches/groups/group-001030-cec6f67874fc_research.md`

## `sources/bpf-next/drivers/acpi/arm64/ffh.c`
- Purpose: ARM64 architecture backend for ACPI FFH operation regions, translating FFH accesses into SMCCC fast calls.
- Important symbols/configuration: `struct acpi_ffh_data`, `acpi_ffh_address_space_arch_setup()`, `acpi_ffh_address_space_arch_handler()`, `acpi_ffh_smccc_owner_allowed()`.
- Dependencies: ACPI FFH metadata, ARM SMCCC 1.2+, SMC vs HVC conduit detection, SMCCC invocation helpers.
- Integration role: allocates per-region context recording call metadata and selected conduit, then handles either 32-bit (`offset == 0`) or 64-bit (`offset == 1`) FFH invocations against the supplied buffer.
- Risks: rejects non-fast calls, disallowed owner ranges, oversized payloads, unsupported offsets, or systems below SMCCC 1.2. The handler mutates the caller’s buffer in place with returned register values.
- Study notes: `memcpy(ffh_ctxt, handler_ctxt, sizeof(ffh_ctxt->info))` copies only the `info` prefix into the freshly allocated context, leaving function pointers intact.
