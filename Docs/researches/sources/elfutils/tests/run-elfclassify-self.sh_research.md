# Research: sources/elfutils/tests/run-elfclassify-self.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-elfclassify-self.sh`
- Purpose/integration: self-hosted predicate checks for `elfclassify` against the built executable, its shared libraries, and possibly object files. It covers flags like `--elf-file`, `--shared`, `--loadable`, `--program`, and the negative forms.
- Risks/study notes: build-environment dependent; it explicitly skips object-file checks when build artifacts are not ELF (for example LTO bitcode). Helpers from unavailable `test-subr.sh` hide the exact self-file discovery.
