# Research: sources/binutils-gdb/gas/config/tc-frv.h

Source group: `group-000180-4fc1be20d1b3`
Grouped report: `Docs/researches/groups/group-000180-4fc1be20d1b3_research.md`

## `sources/binutils-gdb/gas/config/tc-frv.h`
- Purpose: FR-V target glue.
- Important symbols/config: dynamic `TARGET_FORMAT` switching to `elf32-frvfdpic`, big-endian output, `md_cleanup frv_tomcat_workaround`, `TC_FORCE_RELOCATION`, `TC_FORCE_RELOCATION_SUB_LOCAL 1`, `GAS_CGEN_MAX_FIXUPS 1`, custom `HANDLE_ALIGN`.
- Integration role: wires FR-V-specific number formatting, fix adjustability, forced-relocation policy, file-level post-processing, label hook, and custom align fill behavior into generic GAS/CGEN code.
- Risks/study notes: alignment intentionally emits explicit nop words instead of zero fill because zero encodes packed instructions on FR-V; forced-relocation macros are central to avoiding invalid PC-relative simplifications.
