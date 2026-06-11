# Research: sources/bpf-next/kernel/gcov/Makefile

Source group: `group-003914-ecf58faf978d`
Grouped report: `Docs/researches/groups/group-003914-ecf58faf978d_research.md`

## `sources/bpf-next/kernel/gcov/Makefile`
- Purpose: build rules for gcov runtime support objects.
- Important symbols/config: `ccflags-y` defines `SRCTREE` and `OBJTREE`; outputs are `base.o`, `fs.o`, plus compiler-specific pieces `gcc_base.o`, `gcc_4_7.o`, or `clang.o`; specific warning suppressions are applied to compiler-adapter sources.
- Dependencies: compiler selection via `CONFIG_CC_IS_GCC` / `CONFIG_CC_IS_CLANG`, and kbuild flag propagation.
- Integration role: separates common gcov logic from compiler-specific readers/emitters and exposes source/tree path macros to the gcov code.
- Risks: compiler split is structural; wrong object selection would break gcov metadata interpretation for that toolchain.
- Study notes: this file indicates that `base.c` is only part of the subsystem; compiler adapters are elsewhere and likely define the lower-level `gcov_info_*` and event plumbing used here.
