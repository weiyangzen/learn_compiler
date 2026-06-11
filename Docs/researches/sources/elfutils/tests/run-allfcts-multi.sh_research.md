# Research: sources/elfutils/tests/run-allfcts-multi.sh

Source group: `group-004724-1dc3e5df8b4b`
Grouped report: `Docs/researches/groups/group-004724-1dc3e5df8b4b_research.md`

## `sources/elfutils/tests/run-allfcts-multi.sh`
- Purpose: tests `allfcts` against DWZ multi-file/alternate-debug setups and guards against infinite recursion/offset loops.
- Important symbols/configuration: uses fixtures `libtestfile_multi_shared.so`, `testfile_multi_main`, `testfile_multi.dwz`, `testfile-dwzstr`, `testfile-dwzstr.multi`, plus `test-offset-loop` and its alt file. Captures one run through `head -n 20` into `allfcts.out`.
- Coverage visible here: function enumeration across multiple related binaries, DWZ shared debug data, alternate debug file discovery, and robustness when cyclic/looping offset references exist.
- Dependencies/integration role: integration test for libdw alternate-file resolution and `allfcts`’ traversal of shared DWARF data across main/shared objects.
- Risks/study notes: the `head` pipeline indicates a historical risk of nontermination. The second half also documents that `allfcts`’ explicit alt-file mechanism is weak, and that fallback discovery by libdw is relied upon.
