# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_ctx.c

Source group: `group-004599-31e46c38ca6f`
Grouped report: `Docs/researches/groups/group-004599-31e46c38ca6f_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_ctx.c`
- Purpose: broad ctx-pointer safety suite: modifying `PTR_TO_CTX`, helper argument rules, narrow/unaligned/padding access, syscall ctx semantics, and no-rewrite ctx program types.
- Important symbols/config: early naked asm cases cover atomic stores into ctx, arithmetic invalidation, helper calls with ctx-or-null. Macros `narrow_load`, `unaligned_access`, `padding_access`, and `no_rewrite_ctx_access` generate many related tests. C helpers in `?syscall` sections validate fixed/variable/unaligned direct access, helper access, kfunc access, U16_MAX limits, and zero-sized memory handling.
- Dependencies/integration: uses `vmlinux.h`, `bpf_testmod_kfunc.h`, many helper/kfunc calls, and multiple program types including syscall, cgroup, tc, kprobe, tracing, netfilter.
- Risks/study notes: this file encodes two distinct verifier models: syscall ctx is memory-like with bounded offset rules, while most classic ctx types reject modified pointers for helper/kfunc memory args. Read it as the central reference for ctx provenance and rewrite policy.
