# Research: sources/elfutils/backends/aarch64_unwind.c

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/elfutils/backends/aarch64_unwind.c`
Purpose: fallback unwinder for AArch64 when no CFI is present. It reads current LR/FP/SP, uses frame-pointer conventions to recover previous LR/FP/SP from memory, updates register state, and considers unwind valid if stack grows monotonically or FP is zero.

Dependencies: backend unwind hook contract (`setfunc`, `getfunc`, `readfunc`) and fixed FP/LR/SP offsets. Integration role: heuristic unwinding path for frame-pointer-based code.

Risks/study notes: this is intentionally lossy and non-fatal on partial failure; it may advance with a valid LR but invalid FP chain. No PAC stripping occurs here either, which can matter on authenticated return addresses.
