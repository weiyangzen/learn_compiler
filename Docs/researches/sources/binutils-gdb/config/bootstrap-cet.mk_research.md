# Research: sources/binutils-gdb/config/bootstrap-cet.mk

Source group: `group-000166-f214822fe980`
Grouped report: `Docs/researches/groups/group-000166-f214822fe980_research.md`

## `sources/binutils-gdb/config/bootstrap-cet.mk`
Purpose: enable Intel CET control-flow protection during later bootstrap stages.

Important symbols/configuration: adds `-fcf-protection` to stages 2-4. Dependencies: CET-capable compiler/assembler/host. Integration role: bootstrap variant for CET validation. Risks/study notes: no host capability check here; expected to be paired with configure-level CET detection elsewhere.
