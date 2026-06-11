# Research: sources/bpf-next/arch/mips/include/asm/mach-au1x00/cpu-feature-overrides.h

Source group: `group-000773-2d9c738f69f9`
Grouped report: `Docs/researches/groups/group-000773-2d9c738f69f9_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-au1x00/cpu-feature-overrides.h`
Compile-time CPU feature table for Alchemy Au1x00 builds. It pins a mostly MIPS32r1, no-FPU/no-VZ/no-EVA, 32-byte-cache-line profile with explicit cache and exception capabilities. No runtime logic is present; integration role is steering generic MIPS subsystems away from unsupported features. Study note: the file is intentionally conservative and disables many later MIPS architectural options.
