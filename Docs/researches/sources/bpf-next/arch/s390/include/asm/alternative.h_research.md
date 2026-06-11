# Research: sources/bpf-next/arch/s390/include/asm/alternative.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/alternative.h`
Purpose/role: defines s390’s alternative-instruction patching format and assembler/C macros for emitting patch records. Core symbols are the feature encoding macros (`ALT_FACILITY`, `ALT_FEATURE`, `ALT_SPEC`), `struct alt_instr`, and the `ALTERNATIVE` / `ALTERNATIVE_2` families.

Dependencies/integration: used by early and late patching paths through `__apply_alternatives()`, and by inline asm sites such as lowcore/current-task access. Risks/study notes: replacement/original instruction lengths must remain compatible with the `.org` padding logic, and the `ctx/type/data` bitfield format is part of the patch-record ABI.
