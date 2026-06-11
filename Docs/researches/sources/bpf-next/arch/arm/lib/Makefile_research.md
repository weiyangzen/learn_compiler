# Research: sources/bpf-next/arch/arm/lib/Makefile

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/Makefile`
Declares the ARM lib object set, selecting assembly/string/math/uaccess/IO primitives and switching variants by config (`CONFIG_CC_IS_CLANG`, `CONFIG_MMU`, `CONFIG_CPU_32v3`, `CONFIG_UACCESS_WITH_MEMCPY`, `CONFIG_FUNCTION_ERROR_INJECTION`). The generated dependency lines for `csumpartialcopy*.o` on `csumpartialcopygeneric.S` and the special `uaccess_with_memcpy.o` override are the main build-system details; this file is the integration map for low-level arch runtime helpers.
