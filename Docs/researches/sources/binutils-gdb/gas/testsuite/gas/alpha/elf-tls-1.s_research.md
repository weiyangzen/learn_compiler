# Research: sources/binutils-gdb/gas/testsuite/gas/alpha/elf-tls-1.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/alpha/elf-tls-1.s`
Purpose: positive Alpha TLS relocation syntax matrix. Important symbols/config: `!tlsgd`, `!tlsldm`, `!gotdtprel`, `!dtprelhi/lo`, `!dtprel`, `!gottprel`, `!tprelhi/lo`, `!tprel`, paired with `__tls_get_addr`. Dependencies: Alpha TLS relocation parser and literal/jsr use tracking. Integration role: verifies assembler accepts and encodes all main TLS access models. Risks/study: no expected diagnostics inline, so value is in emitted relocs, especially GD/LDM pairing discipline.
