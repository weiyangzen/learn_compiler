# Research: sources/binutils-gdb/gold/testsuite/weak_plt.sh

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/weak_plt.sh`
- Purpose: runs `weak_plt` with `LD_PRELOAD=./weak_plt_shared.so` to test weak undefined call through PLT/runtime interposition.
- Deps/role: execution-only harness. Risk/study: environment-variable dependency is part of the test.
