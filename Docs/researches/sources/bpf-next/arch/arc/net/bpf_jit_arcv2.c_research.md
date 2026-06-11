# Research: sources/bpf-next/arch/arc/net/bpf_jit_arcv2.c

Source group: `group-000683-c8ad286fa701`
Grouped report: `Docs/researches/groups/group-000683-c8ad286fa701_research.md`

## `sources/bpf-next/arch/arc/net/bpf_jit_arcv2.c`
Purpose: ARCv2-specific eBPF JIT backend that maps BPF virtual registers to ARC registers and emits concrete ARCv2 instruction encodings for ALU, memory, jumps, calls, prologue/epilogue, and endianness operations. Important symbols include the `bpf2arc` register map, low-level opcode/field macros, encoder helpers like `arc_mov_i`, `arc_ld_r`, `arc_bcc`, public backend hooks like `mov_r64_i64`, `load_r`, `gen_jmp_{32,64}`, `gen_func_call`, `arc_prologue`, and `arc_epilogue`, plus range checks such as `IN_S9_RANGE` and the 64-bit jump templates in `arcv2_64_jccs`. Dependencies are the ARC ABI, BPF register semantics, kernel BPF constants, and the core JIT layer’s two-pass size/emission model. Integration role: this is the code generator that the generic ARC JIT core delegates to for every emitted instruction sequence. Risks/study notes: fixed-size emission for relocatable immediates/calls is a deliberate anti-divergence measure across passes, and many 64-bit operations are synthesized from 32-bit ARC instructions, so carry/sign behavior is the main thing to audit.
