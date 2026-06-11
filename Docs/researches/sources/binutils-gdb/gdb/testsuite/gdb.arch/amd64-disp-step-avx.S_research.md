# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-disp-step-avx.S

Source group: `group-000368-90098d1c79c1`
Grouped report: `Docs/researches/groups/group-000368-90098d1c79c1_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-disp-step-avx.S`
Purpose: displaced-stepping testcase for RIP-relative AVX instructions. Important symbols: `test_rip_vex2` with `vmovsd ro_var(%rip),%xmm0`, `test_rip_vex3` with `vextractf128 $0x0,%ymm0,var128(%rip)`, and labeled end points plus embedded data. Dependencies: x86-64 AVX assembler support and GDB displaced-stepping logic. Integration role: checks that relocated/emulated execution preserves RIP-relative addressing for both VEX2 and VEX3 encodings. Risks/study notes: raw data immediately follows code, so debugger symbol boundaries matter.
