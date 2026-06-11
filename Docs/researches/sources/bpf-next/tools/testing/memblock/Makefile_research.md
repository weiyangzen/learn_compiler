# Research: sources/bpf-next/tools/testing/memblock/Makefile

Source group: `group-004571-3ab8bf3ed623`
Grouped report: `Docs/researches/groups/group-004571-3ab8bf3ed623_research.md`

## `sources/bpf-next/tools/testing/memblock/Makefile`
Purpose: build recipe for the userspace memblock simulator/test harness. Important configuration: sanitizer-heavy `CFLAGS/LDFLAGS`, `TARGETS = main`, assembled object lists for simulator dependencies and test suites, optional `BUILD=32`, and generated symlink targets for kernel headers/source.

Dependencies are local stub headers, `../../../mm/memblock.c`, `../../lib` via `vpath`, and `scripts/Makefile.include`. Integration role is bridging kernel source into a standalone userspace executable without copying the implementation. Risks/study notes: the build depends on symlink creation and host `libasan`; cleaning removes symlinks, and `32BIT_PHYS_ADDR_T` is advertised in help but not directly visible in this file’s flags.
