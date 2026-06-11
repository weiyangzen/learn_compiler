# Research: sources/binutils-gdb/gas/testsuite/gas/arm/arch6zk.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/arch6zk.s`
Purpose: ARMv6K/ZK instruction coverage. Important symbols/config: `clrex`, `ldrex*`/`strex*`, `sev/wfe/wfi/yield`, `nop {imm}`, and `smc`. Dependencies: v6K exclusive-access and v6Z security instruction encoders. Integration role: broad v6 extension regression. Risks/study: includes conditional variants and 32-byte alignment for arm-aout.
