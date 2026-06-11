# Research: sources/elfutils/tests/run-debuginfod-dlopen.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-debuginfod-dlopen.sh`
Purpose: verifies debuginfod client-library dlopen hooks let elfutils resolve separate debuginfo automatically from a running local server. It builds a binary with a tricky filename (`p+r%o$g`), strips debug info into a separate file, indexes both, then runs `${abs_builddir}/debuginfod_build_id_find -e ... 1`. Integration role is dynamic debuginfo acquisition without explicit `debuginfod-find` CLI use. Risk: shell quoting around special characters is delicate and this test needs live compiler/server support.
