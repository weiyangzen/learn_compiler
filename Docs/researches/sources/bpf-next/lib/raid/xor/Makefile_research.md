# Research: sources/bpf-next/lib/raid/xor/Makefile

Source group: `group-003979-bdfc20a66040`
Grouped report: `Docs/researches/groups/group-003979-bdfc20a66040_research.md`

## `sources/bpf-next/lib/raid/xor/Makefile`
Purpose: Kbuild recipe for the RAID XOR library, architecture-specific accelerators, and tests.
Important symbols/configuration: `obj-$(CONFIG_XOR_BLOCKS) += xor.o`; `xor-y` aggregates generic core objects and prefetch/8regs/32regs variants; per-arch objects are selected by config symbols like `CONFIG_ARM64`, `CONFIG_X86_64`, `CONFIG_CPU_HAS_LSX`; `obj-y += tests/` always descends into tests subdir; arch-specific `CFLAGS_*` add include paths or FPU/Altivec flags.
Dependencies: `CONFIG_XOR_BLOCKS`, `CONFIG_XOR_BLOCKS_ARCH`, arch feature symbols, and toolchain support for the injected flags.
Integration role: central build matrix for generic plus optimized XOR implementations.
Risks: architecture-specific compilation depends on correct compiler flags and source availability; unconditional `obj-y += tests/` means test subtree build inclusion is controlled inside that subtree, not here.
Study notes: `CFLAGS_xor-core.o += -I$(src)/$(SRCARCH)` is only applied when `CONFIG_XOR_BLOCKS_ARCH=y`, so generic core can see arch-specific headers when optimized backends are active.
