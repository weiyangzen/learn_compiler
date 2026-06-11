# Research: sources/bpf-next/tools/arch/x86/include/asm/io.h

Source group: `group-004414-27cf9c8bd714`
Grouped report: `Docs/researches/groups/group-004414-27cf9c8bd714_research.md`

## `sources/bpf-next/tools/arch/x86/include/asm/io.h`
- Provides tools-side x86 MMIO helpers via inline asm: `readb/readw/readl`, relaxed/raw variants, matching writes, and 64-bit `readq/writeq` on `__x86_64__`. `iosubmit_cmds512()` repeatedly issues `movdir64b()` in 64-byte units.
- Depends on `linux/compiler.h`, `linux/types.h`, `special_insns.h`, and finally `asm-generic/io.h`. Integration role is giving userspace tools/kernel-adjacent code a familiar x86 MMIO surface. Risks: ordering comes only from `"memory"` clobbers on the non-relaxed forms, `iosubmit_cmds512()` requires CPU support and 64-byte alignment, and the helper explicitly does not imply a post-write barrier.
