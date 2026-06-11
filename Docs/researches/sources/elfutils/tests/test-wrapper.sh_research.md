# Research: sources/elfutils/tests/test-wrapper.sh

Source group: `group-004730-a8730a550c19`
Grouped report: `Docs/researches/groups/group-004730-a8730a550c19_research.md`

## `sources/elfutils/tests/test-wrapper.sh`
Purpose: outer wrapper used by the build system to prepare library search paths and choose built vs installed execution mode. Important configuration is the `installed` sentinel argument, `elfutils_testrun` selection, `LD_LIBRARY_PATH` composition, `program_transform_name`, and the distinction between shell scripts (delegate with environment) and binaries (optionally wrapped by valgrind directly). Integration role is bridging Automake-style test invocation to the common shell helpers; risk is environment sensitivity, especially around rpath-enabled builds and installed-library lookup.
