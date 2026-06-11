# Research: sources/binutils-gdb/gas/testsuite/gas/arm/armv8-a+rdma.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/armv8-a+rdma.s`
Purpose: ARMv8.1 RDM/RDMA extension coverage. Important symbols/config: macros generate `vqrdmlah/vqrdmlsh` vector and scalar-lane forms in ARM and Thumb. Dependencies: RDM opcode tables and lane-index parsing. Integration role: positive regression for dot-product-like rounding multiply-accumulate instructions. Risks/study: macro splits s16 vs s32 lane counts.
