# Research: sources/binutils-gdb/gas/testsuite/gas/arm/armv8-ar.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8-ar.s`
Purpose: broad ARMv8-A/R instruction coverage. Important symbols/config: `sevl`, `hlt`, `dcps1/2/3`, acquire/release loads/stores (`stl*`, `lda*`, `stlex*`, `ldaex*`) in ARM and Thumb. Dependencies: ARMv8 opcode tables and state-specific immediate ranges. Integration role: acceptance baseline complementing bad/deprecation files. Risks/study: register choices probe high-reg and pair encodings.
