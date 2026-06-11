# Research: sources/bpf-next/arch/s390/tools/gcc-thunk-extern.sh

Source group: `group-000875-0e8166ea89a0`
Grouped report: `Docs/researches/groups/group-000875-0e8166ea89a0_research.md`

## `sources/bpf-next/arch/s390/tools/gcc-thunk-extern.sh`
Small compile probe script for a specific GCC/binutils thunk configuration. It feeds a C snippet to the compiler and succeeds only if `-mindirect-branch=thunk-extern`/`-mfunction-return=thunk-extern` do not trigger a section-type conflict. Integration role is toolchain capability validation; study note: it is effectively a negative-regression test, not a runtime tool.
