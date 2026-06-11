# Research: sources/bpf-next/include/soc/fsl/cpm.h

Source group: `group-003846-a6d6b1b550c9`
Grouped report: `Docs/researches/groups/group-003846-a6d6b1b550c9_research.md`

## `sources/bpf-next/include/soc/fsl/cpm.h`
Shared CPM/QE header for parameter RAM layouts, USB controller layout, function-code bits, CPM opcodes, buffer descriptors, BD status flags for multiple protocols, and a small API (`cpm_command`, `cpm2_gpiochip_add32`). It also includes `<soc/fsl/qe/qe.h>`, making it part of the broader QE/CPM stack.

Integration role is common low-level descriptor/register vocabulary reused across CPM and QE drivers. Risks include protocol-overloaded BD flag meanings, CPM1 vs non-CPM1 differences, packed layout dependencies, and a circular include relationship with QE headers that works only because most usage is declarations/macros. Study note: many later QE/UCC headers build directly on these BD and function-code definitions.
