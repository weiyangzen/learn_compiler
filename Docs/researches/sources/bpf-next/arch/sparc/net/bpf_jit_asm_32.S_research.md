# Research: sources/bpf-next/arch/sparc/net/bpf_jit_asm_32.S

Source group: `group-000896-9303d1489d89`
Grouped report: `Docs/researches/groups/group-000896-9303d1489d89_research.md`

## `sources/bpf-next/arch/sparc/net/bpf_jit_asm_32.S`
Purpose: helper routines that 32-bit classic BPF JIT code calls for packet data loads and slow paths. Important symbols: `bpf_jit_load_{word,half,byte,byte_msh}` plus positive/negative-offset variants, slow-path calls to `skb_copy_bits` and `bpf_internal_load_pointer_neg_helper`, and shared `bpf_error` return-to-zero epilogue using saved `%o7`. Dependencies/integration: compiler emits calls into these labels depending on offset class and alignment; relies on register assignments from `bpf_jit_32.h`. Risks/study notes: correctness depends on leaf-call conventions and `r_saved_O7`; negative-offset validation against `SKF_MAX_NEG_OFF` is explicit and helper-return-null leads to silent packet reject (`0`).
