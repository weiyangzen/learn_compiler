# Research: sources/elfutils/tests/run-nm-self.sh

Source group: `group-004727-7b1f358c60fc`
Grouped report: `Docs/researches/groups/group-004727-7b1f358c60fc_research.md`

## `sources/elfutils/tests/run-nm-self.sh`
Purpose: matrix smoke-test for `src/nm` option combinations on ELF REL, EXEC, and DYN files built from elfutils itself.

Important symbols/configuration: loops over `--debug-syms`, `--defined-only`, `--dynamic`, `--extern-only`; output format variants; sorting variants; skips `--dynamic` for ET_REL and bitcode files via `is_obj_bitcode`.

Dependencies/integration: depends on `src/nm`, the build outputs `nm.o`, `nm`, `libelf.so`, and the harness helper. This is broad CLI coverage rather than symbol-content verification.

Risks/study notes: no golden output means failures are mainly crashes or option-handling errors. The nested option matrix is useful for catching combinatorial regressions.
