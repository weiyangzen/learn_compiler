# Research: sources/elfutils/tests/run-find-prologues.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-find-prologues.sh`
- Purpose/integration: golden-output regression for function-prologue detection across several binaries, including plain C and C++ destructor/mangled-name cases. It checks discovered function names with start and prologue-end PCs.
- Risks/study notes: tightly coupled to exact code generation and address layouts in the prerecorded corpora. Good at catching heuristic regressions in prologue finding, but likely noisy if corpora are rebuilt differently.
