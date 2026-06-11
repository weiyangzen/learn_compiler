# Research: sources/binutils-gdb/gas/testsuite/gas/arc/attr-autodetect-1.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/attr-autodetect-1.s`
Purpose: ARC attribute auto-detection stimulus. Important symbols/config: `.cpu archs`, SDA relocation `@a@sda`, TLS GD relocation `@var@tlsgd`, and PLT branch `@a@plt`. Dependencies: backend attribute inference from used ISA/ABI features. Integration role: checks that emitted ARC attributes reflect observed relocations/features, not just `.cpu`. Risks/study: no explicit `.arc_attribute`; inference is the point.
