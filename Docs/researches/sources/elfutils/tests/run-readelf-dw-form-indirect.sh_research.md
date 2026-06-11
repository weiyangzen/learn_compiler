# Research: sources/elfutils/tests/run-readelf-dw-form-indirect.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-readelf-dw-form-indirect.sh`
Purpose: detailed regression for `readelf --debug-dump=info` on a BOLT-rewritten binary that uses `DW_FORM_indirect` extensively.

Important symbols/configuration: fixture `testfile-dw-form-indirect`; large expected info dump spans primitive/base types, libc structure types, abstract/inlined subroutines, ranges, locations, and GNU call-site info.

Dependencies/integration: depends on `src/readelf` and a post-processed optimization fixture described in comments. Integration role is broad DWARF info-dump correctness when indirection forms and rewritten layout coexist.

Risks/study notes: very large golden output is fragile, but it exercises many subsystems at once: form decoding, inlining, location lists, ranges, and GNU extensions. This is one of the richer fixtures in the set for studying optimized/debug-rewritten binaries.
