# Research: sources/elfutils/tests/run-elfputzdata.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-elfputzdata.sh`
- Purpose/integration: exercises the `elfputzdata` helper to decide which sections are compressible under GNU or ELF modes for representative ELF32/64/BE binaries. The output captures a policy boundary: runtime/alloc/linkage sections are rejected while debug, string, note, and some empty sections are accepted.
- Risks/study notes: exact section names, indices, and sizes are corpus-dependent. This is mostly decision-logic coverage, not a follow-up validation of rewritten files.
