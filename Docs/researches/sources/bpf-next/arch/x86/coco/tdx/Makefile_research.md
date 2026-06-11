# Research: sources/bpf-next/arch/x86/coco/tdx/Makefile

Source group: `group-000902-6c4431f823ac`
Grouped report: `Docs/researches/groups/group-000902-6c4431f823ac_research.md`

## `sources/bpf-next/arch/x86/coco/tdx/Makefile`
Purpose: lists the TDX guest object files built into the x86 confidential-computing subtree.

Important symbols/configuration: `obj-y += debug.o tdcall.o tdx.o tdx-shared.o`.

Dependencies: Kbuild object aggregation only.

Integration role: defines the compilation unit boundary for TDX support: debug printers, TDCALL assembly ABI, shared memory acceptance/hypercall helpers, and the main guest runtime.

Risks: none in logic, but object ordering matters when reasoning about where symbols originate.

Study notes: useful as an index into the TDX implementation split.
