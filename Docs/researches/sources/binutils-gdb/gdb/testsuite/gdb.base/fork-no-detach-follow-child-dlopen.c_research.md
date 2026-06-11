# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/fork-no-detach-follow-child-dlopen.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/fork-no-detach-follow-child-dlopen.c`
Purpose: parent forks, child `dlopen`s a library and calls `add`, testing follow-child without detaching and late library load. Key symbols/config: macro `SHLIB_PATH`, child `dlopen`/`dlsym`, parent `waitpid` assertion. Dependencies/integration: POSIX process APIs and runtime loader. Risks/study notes: parent error check is slightly odd because the `assert` only runs if `waitpid` returned `-1`; still, intended success path is child exit code `0`.
