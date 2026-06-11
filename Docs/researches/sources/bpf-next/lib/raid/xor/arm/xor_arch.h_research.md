# Research: sources/bpf-next/lib/raid/xor/arm/xor_arch.h

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/arm/xor_arch.h`
- ARM XOR arch registration policy: always registers scalar/generic templates, optionally NEON.
- `arch_xor_init()` adds `xor_block_arm4regs`, `xor_block_8regs`, `xor_block_32regs`, and under `CONFIG_KERNEL_MODE_NEON` registers `xor_block_neon` if `cpu_has_neon()`. Integration note: the inner NEON symbol `xor_gen_neon_inner()` is declared here for glue/implementation linkage.
