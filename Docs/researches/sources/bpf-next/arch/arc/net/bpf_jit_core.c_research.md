# Research: sources/bpf-next/arch/arc/net/bpf_jit_core.c

Source group: `group-000683-c8ad286fa701`
Grouped report: `Docs/researches/groups/group-000683-c8ad286fa701_research.md`

## `sources/bpf-next/arch/arc/net/bpf_jit_core.c`
Purpose: architecture-independent orchestration layer for ARC eBPF JIT compilation, including dry-run sizing, emission, relocation patching, buffer allocation, prologue/body/epilogue handling, and optional second pass for unresolved calls or pseudo-function immediates. Important symbols are `jit_context`, `arc_jit_data`, `jit_prepare`, `jit_compile`, `jit_finalize`, `do_normal_pass`, `do_extra_pass`, `handle_insn`, `handle_jumps`, `handle_call`, `handle_ld_imm64`, and `bpf_int_jit_compile`. Dependencies are Linux BPF core services (`bpf_jit_binary_alloc`, `bpf_jit_get_func_addr`, `bpf_prog_fill_jited_linfo`, verifier metadata) and the backend API from `bpf_jit.h`. Integration role: this file is the front-end/driver for the ARCv2 backend, translating BPF instruction streams into executable JIT buffers with relocation support. Risks/study notes: correctness depends on dry-run and real emission producing identical lengths; the code explicitly checks for divergence, and the extra-pass path is central for multi-function BPF programs and pseudo relocations.
