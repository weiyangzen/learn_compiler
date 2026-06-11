# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_global_subprogs.c

Source group: `group-004599-31e46c38ca6f`
Grouped report: `Docs/researches/groups/group-004599-31e46c38ca6f_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_global_subprogs.c`
- Purpose: broad testbed for global subprogram verification, lazy validation, argument tags, `__arg_ctx`, dynptr passing, syscall-tailcall ctx constraints, and void-return misuse.
- Important symbols/config: `global_bad/good/...` show transitive validation and dead/global call behavior; `subprog_nullable_ptr_bad`, `subprog_nonnull_ptr_good`, `subprog_ctx_tag`, many `__arg_ctx` typed wrappers across raw_tp/tp/kprobe/perf/iter/fentry/lsm/struct_ops/syscall, `syscall_prog_array` for tail-call ctx tests, `subprog_dynptr`, and `foo()` for void-return handling.
- Dependencies/integration: heavy use of `vmlinux.h`, tracing helpers, kfuncs, `err.h`, struct_ops section, dynptr helpers, and various attach types.
- Risks/study notes: this is a central file for how global functions are assumed-valid first and validated on demand. It also documents the special treatment of syscall ctx as a tail-callable memory-like object and the stricter rules for passing modified ctx into global subprogs.
