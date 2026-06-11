# Research: sources/bpf-next/arch/arm/include/asm/vermagic.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/vermagic.h`
Purpose: extends module version magic with ARM-specific ABI/build traits. Key symbols/config: architecture version tag, phys-virt patching tag `p2v8`, Thumb-2 tag, and composed `MODULE_ARCH_VERMAGIC`. Dependencies/integration: module loader uses this to reject incompatible modules. Risks/study notes: Thumb-vs-ARM and patched-physvirt differences are treated as module ABI distinctions.
