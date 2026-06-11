# Research: sources/bpf-next/scripts/check_extable.sh

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/scripts/check_extable.sh`
- Purpose: validates that relocations from an object's `__ex_table` point only to expected executable sections, diagnosing suspicious references.
- Important symbols: white list `.text,.fixup`; helpers parse `objdump` output to map relocations back to sections/symbols; special handling for `.altinstr_replacement` traces through `.altinstructions` to the real target.
- Dependencies/integration: uses `file`, `objdump`, `addr2line`, Bash functions, and expects ELF objects.
- Risks/study notes: executable but non-whitelisted targets only warn; non-executable targets are hard errors. Debug info is optional but strongly improves diagnostics. The script relies heavily on current `objdump` text formats.
