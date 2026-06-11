# Research: sources/bpf-next/arch/powerpc/tools/Makefile

Source group: `group-000854-95799ba161a3`
Grouped report: `Docs/researches/groups/group-000854-95799ba161a3_research.md`

## `sources/bpf-next/arch/powerpc/tools/Makefile`
- Purpose: build rule for generating `vmlinux.arch.S`, which holds ftrace out-of-line stub metadata/space for powerpc.
- Important symbols/config: custom command `gen_ftrace_ool_stubs`, script input `ftrace-gen-ool-stubs.sh`, config inputs `CONFIG_PPC_FTRACE_OUT_OF_LINE_NUM_RESERVE`, `CONFIG_64BIT`, and tool `$(OBJDUMP)`.
- Dependencies: Kbuild `if_changed`, `vmlinux.o`, and the shell script in the same directory.
- Integration role: runs late enough to inspect relocations in `vmlinux.o` and emit an assembly file consumed by the final link.
- Risks: correctness depends on `objdump` output format and on the reserve count config matching kernel text growth.
- Study notes: pair this file with `ftrace-gen-ool-stubs.sh`; the Makefile is just the plumbing.
