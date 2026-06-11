# Research: sources/bpf-next/kernel/bpf/core.c

Source group: `group-003901-5f14c9575b43`
Grouped report: `Docs/researches/groups/group-003901-5f14c9575b43_research.md`

## `sources/bpf-next/kernel/bpf/core.c`
- Purpose: central BPF runtime/core implementation. This file spans program allocation/freeing, interpreter dispatch, JIT support and code patching, program-array management, helper stubs, kallsyms integration, and assorted runtime utilities.
- Important symbols: allocation/free paths `bpf_prog_alloc*()`, `bpf_prog_realloc()`, `__bpf_prog_free()`, `bpf_prog_free()`; runtime selection via `__bpf_prog_select_runtime()` and `bpf_prog_jit_compile()`; interpreter engine `___bpf_prog_run()` plus generated stack-size-specialized wrappers; patching/editing helpers `bpf_patch_insn_single()`, `bpf_remove_insns()`, `bpf_adj_branches()`, `bpf_adj_linfo()`.
- JIT/tooling role: maintains JIT image allocation (`bpf_jit_binary_alloc`, pack allocator, modmem charging), kallsyms exposure (`bpf_prog_kallsyms_add/del`, lookup helpers), line-info to JIT-address mapping (`bpf_prog_fill_jited_linfo()`), constant blinding (`bpf_jit_blind_constants()`), and many architecture-overridable weak hooks for helper inlining, far kfunc calls, exceptions, arena support, timed `may_goto`, etc.
- ABI/integration: exports helper prototypes and runtime helpers (`bpf_tail_call_proto`, `__bpf_call_base`, random/cpu-id helpers), defines public opcode whitelist in `bpf_opcode_in_insntable()`, manages `bpf_prog_array` storage/copy/update/delete semantics used by many subsystems, and checks map/program compatibility for prog-array/tail-call use.
- Configuration/dependencies: large behavior split under `CONFIG_BPF_JIT`, `CONFIG_BPF_JIT_ALWAYS_ON`, `CONFIG_BPF_SYSCALL`, `CONFIG_CGROUP_BPF`, `CONFIG_FINEIBT`, `CONFIG_PERF_EVENTS`; depends on execmem, RCU, kallsyms, BTF, memcg, tracepoints, and architecture backends.
- Risks/study notes: this is a high-coupling file with many lifetime edges; branch-adjustment logic during patching must keep call/jump offsets valid; blinding rewrites rely on special AX-register conventions; deferred freeing tears down maps/BTFs/subprogs asynchronously; interpreter uses computed gotos and explicit handling for rewritten/internal opcodes, so opcode table consistency matters.
