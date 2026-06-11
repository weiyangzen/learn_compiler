# Research: sources/elfutils/tests/run-strip-strmerge.sh

Source group: `group-004730-a8730a550c19`
Grouped report: `Docs/researches/groups/group-004730-a8730a550c19_research.md`

## `sources/elfutils/tests/run-strip-strmerge.sh`
Purpose: validates strip/unstrip round-tripping when `.shstrtab` and `.strtab` have been merged by the helper `tests/elfstrmerge`. Important flow is `elfstrmerge -> strip -f -> unstrip -> elfcmp` for both ET_EXEC and ET_REL inputs, with an `is_obj_bitcode` skip for bitcode fixtures. Integration role is to check that section/string-table aliasing does not confuse `strip`, `unstrip`, or `elflint`; risk is that it only asserts whole-file equivalence and not intermediate layout details, so failures localize poorly.
