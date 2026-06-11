# Research: sources/binutils-gdb/config/bootstrap-debug-big.mk

Source group: `group-000166-f214822fe980`
Grouped report: `Docs/researches/groups/group-000166-f214822fe980_research.md`

## `sources/binutils-gdb/config/bootstrap-debug-big.mk`
Purpose: bootstrap compare mode that saves final RTL/insn dumps in stage2 and stage3 to trade disk space for less recompilation.

Important symbols/configuration: `-fdump-final-insns` on stages 2 and 3, `do-compare` via `contrib/compare-debug`. Dependencies: compare-debug script, make variable `do-compare`. Integration role: alternate debug-compare policy during bootstrap. Risks/study notes: heavy disk usage by design.
