# Research: sources/bpf-next/tools/testing/selftests/livepatch/test_modules/Makefile

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/livepatch/test_modules/Makefile`
- Purpose: builds the livepatch kernel test modules as an external Kbuild tree.
- Key symbols: `obj-m += ...` enumerates all module objects; `KDIR ?= /lib/modules/$(uname -r)/build`; `modules` and `clean` are conditional on `KDIR` existing.
- Dependencies: kernel build tree and Kbuild external-module interface.
- Integration role: supplies all in-kernel artifacts needed by the shell tests.
- Risks/study notes: silently skips module build/clean if `KDIR` is absent, leaving failure to later runtime checks.
