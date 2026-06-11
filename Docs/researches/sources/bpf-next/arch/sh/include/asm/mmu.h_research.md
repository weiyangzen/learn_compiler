# Research: sources/bpf-next/arch/sh/include/asm/mmu.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/mmu.h`
- Purpose/key symbols: PMB and `mm_context_t` definition. Provides PMB register/bit constants, per-mm context fields (`id`, `vdso`, nommu `end_brk`, FDPIC loadmaps), and PMB mapping APIs with stubs when `CONFIG_PMB` is off.
- Dependencies/integration/risks: Depends on threads/page types and config combinations (`CONFIG_MMU`, `CONFIG_PMB`, `CONFIG_29BIT`, `CONFIG_BINFMT_ELF_FDPIC`). Risk is dual-mode behavior: 29-bit vs 32-bit and PMB-enabled vs stubbed mappings materially change address translation behavior.
