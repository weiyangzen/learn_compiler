# Research: sources/bpf-next/arch/powerpc/tools/check-fpatchable-function-entry.sh

Source group: `group-000854-95799ba161a3`
Grouped report: `Docs/researches/groups/group-000854-95799ba161a3_research.md`

## `sources/bpf-next/arch/powerpc/tools/check-fpatchable-function-entry.sh`
- Purpose: compiler capability probe for `-fpatchable-function-entry` on ppc64 ELFv2.
- Important symbols/config: hard-codes `-m64 -mabi=elfv2`, tests both for section emission (`__patchable_function_entries`) and for two NOPs after the local entry point.
- Dependencies: shell pipeline using the provided compiler command, `grep`, and `awk`.
- Integration role: likely used by Kconfig/Kbuild feature detection to decide whether function-entry patching support is usable.
- Risks: tightly coupled to assembler text shape; compiler output format changes can break detection without the feature actually being broken.
- Study notes: the second probe is more specific than simple flag existence; it validates the exact codegen contract the arch relies on.
