# Research: sources/bpf-next/kernel/bpf/fixups.c

Source group: `group-003902-7b6d28da16f9`
Grouped report: `Docs/researches/groups/group-003902-7b6d28da16f9_research.md`

## `sources/bpf-next/kernel/bpf/fixups.c`
- Purpose: central post-verification rewrite pipeline for BPF programs: patch instructions, adjust metadata, convert context access, prepare JIT subprograms, inline helpers, and strip dead code/NOPs.
- Important symbols: `bpf_patch_insn_data()`, `adjust_*` helpers, `bpf_opt_remove_dead_code()`, `bpf_convert_ctx_accesses()`, `jit_subprogs()/bpf_jit_subprogs()`, `bpf_fixup_call_args()`, `bpf_do_misc_fixups()`, `inline_bpf_loop()`, `bpf_remove_fastcall_spills_fills()`.
- Configuration/details: behavior branches heavily on JIT capability (`bpf_jit_needs_zext`, `bpf_jit_supports_*`, `CONFIG_BPF_JIT_ALWAYS_ON`), program type/attach type, exception support, and verifier aux annotations (`zext_dst`, `nospec`, `alu_state`, `ptr_type`, loop inline state).
- Dependencies: verifier state (`bpf_verifier_env`), BTF/kfunc tables, JIT backends, perf/XDP helpers, program-type-specific ctx conversion callbacks, line info and poke descriptor machinery.
- Integration role: this is the bridge between verifier analysis and executable form. It keeps instruction stream, aux data, subprog starts, line info, and JIT poke metadata in sync while rewriting the program.
- Risks: offset/accounting bugs here are high impact because every patch must update multiple parallel structures consistently. JIT fallback is intentionally restricted: non-JITed programs cannot keep kfunc calls, stack args, callbacks, or some bpf-to-bpf/tail-call combinations.
- Study notes: read in layers: metadata-adjust helpers first, then small optimizers, then `bpf_convert_ctx_accesses()`, then `bpf_do_misc_fixups()`, then `jit_subprogs()`. The recurring pattern is “patch instructions, then adjust every index-bearing side table”.
