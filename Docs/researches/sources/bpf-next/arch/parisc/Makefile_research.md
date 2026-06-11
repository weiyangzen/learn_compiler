# Research: sources/bpf-next/arch/parisc/Makefile

Source group: `group-000801-fa8eacded044`
Grouped report: `Docs/researches/groups/group-000801-fa8eacded044_research.md`

## `sources/bpf-next/arch/parisc/Makefile`
Architecture kbuild glue for PA-RISC: selects `KBUILD_IMAGE`, `LD_BFD`, default defconfigs, compiler triples, per-CPU `-march/-mschedule` tuning, module/kernel CFLAGS, and install/boot targets like `bzImage`, `vmlinuz`, `palo`, and `lifimage`. It depends on core kbuild helpers, `arch/parisc/boot`, VDSO sub-builds, and the external `palo` tool; main risks are silent cross-toolchain autodetection, 64-bit builds needing 32-bit tools for VDSO/compat, and the explicit `vdso_prepare` hack that works around a build-order cycle.
