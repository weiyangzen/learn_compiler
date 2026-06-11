# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/linkdebug.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/linkdebug.s`
Purpose: separate debug-info sidecar file for alternate debug-link testing. Key symbols/config: `.note.gnu.build-id` with 24-byte build ID, `.debug_abbrev` including `DW_FORM_GNU_strp_alt`, and `.debug_str` strings `string-3`/`string-4`. Integration: paired with a main object via `.gnu_debugaltlink` according to the comment; tests alternate string resolution and repeated `.debug_str` dumping. Risks/study: no `.debug_info` CU is emitted here, so consumers must treat it as auxiliary material.
