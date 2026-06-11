# Research: sources/bpf-next/arch/x86/include/asm/Kbuild

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/include/asm/Kbuild`
- Purpose: header-generation/build metadata for `arch/x86/include/asm`.
- Important symbols/config: `generated-y` lists generated headers like `syscalls_*`, `cpufeaturemasks.h`, `xen-hypercalls.h`; `generic-y` lists generic asm headers re-exported for x86.
- Dependencies/integration: consumed by kbuild’s header generation/install logic.
- Risks/study notes: changing these entries affects exported/generated header availability across the architecture tree.
