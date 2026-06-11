# Research: sources/elfutils/tests/run-elflint-test.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-elflint-test.sh`
- Purpose/integration: targeted elflint regressions for copy-relocation diagnostics, quiet success on representative binaries, compressed-output revalidation, an s390x hash edge case, and `.dwo` debug-section recognition. Important knobs are `-q`, `--gnu-ld`, and `--gnu --debug`.
- Risks/study notes: selective rather than exhaustive; each corpus encodes one historical bug or class of layout. In-place compression of test files makes later checks explicitly validate compressed-section handling too.
