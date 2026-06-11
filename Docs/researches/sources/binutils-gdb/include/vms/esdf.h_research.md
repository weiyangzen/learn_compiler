# Research: sources/binutils-gdb/include/vms/esdf.h

Source group: `group-000492-023ebf691a69`
Grouped report: `Docs/researches/groups/group-000492-023ebf691a69_research.md`

## `sources/binutils-gdb/include/vms/esdf.h`
- Purpose: external layout for an Extended GSD Global Symbol Definition.
- Important symbols: `struct vms_esdf` embeds `vms_egsy`, then stores `value`, `code_address`, `ca_psindx`, `psindx`, and a fixed-capacity name; `ESDF__B_NAMLNG` gives the byte offset of `namlng`.
- Dependencies: requires `struct vms_egsy` from `egsy.h`, but does not include it directly.
- Integration role: concrete symbol-definition payload under the EGSD record family.
- Risks/study notes: dual psect indices (`ca_psindx` and `psindx`) imply separate addressing contexts; misuse would silently corrupt relocation/symbol interpretation.
