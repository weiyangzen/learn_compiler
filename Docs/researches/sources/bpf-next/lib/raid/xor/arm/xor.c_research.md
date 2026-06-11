# Research: sources/bpf-next/lib/raid/xor/arm/xor.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/arm/xor.c`
- ARM scalar/inline-asm backend using `ldmia`/`stmia` and fixed register assignments to process 2-5 source buffers.
- `xor_arm4regs_{2..5}` are wrapped by `DO_XOR_BLOCKS(arm4regs, ...)` into `xor_block_arm4regs`; dependencies are `xor_impl.h` and ARM register conventions. Risk: register pinning (`r4`..`lr`) and chunk-size math differ between variants (`/4` vs `/2`), so this code is tightly coupled to ARM ABI/compiler behavior.
