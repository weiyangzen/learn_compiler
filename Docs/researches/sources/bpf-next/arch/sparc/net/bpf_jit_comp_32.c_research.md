# Research: sources/bpf-next/arch/sparc/net/bpf_jit_comp_32.c

Source group: `group-000896-9303d1489d89`
Grouped report: `Docs/researches/groups/group-000896-9303d1489d89_research.md`

## `sources/bpf-next/arch/sparc/net/bpf_jit_comp_32.c`
Purpose: classic BPF-to-SPARCv8 JIT compiler for sparc32. Important symbols/configuration: opcode-encoding macros, `seen` feature flags (`SEEN_DATAREF`, `SEEN_XREG`, `SEEN_MEM`), dozens of `emit_*` helpers, two-phase size convergence via `addrs[]`, and exported `bpf_jit_compile()/bpf_jit_free()`. Dependencies/integration: emits calls to helper stubs in `bpf_jit_asm_32.S`, allocates executable memory with `execmem_alloc`, uses `struct sk_buff` layout directly, and supports ancillary SKF fields and BPF scratch memory. Risks/study notes: branch offset computation is subtle and documented inline; division-by-zero paths are manually synthesized, unsupported filter opcodes abort JIT, and comments mention convergence/error cases (`bpb_jit_compile` typo in logs is visible).
