# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_global_ptr_args.c

Source group: `group-004599-31e46c38ca6f`
Grouped report: `Docs/researches/groups/group-004599-31e46c38ca6f_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_global_ptr_args.c`
- Purpose: tests global subprog argument tags for trusted, nullable, untrusted, and untrusted-mem BTF pointers.
- Important symbols/config: weak global subprogs such as `subprog_trusted_task_nullable`, `subprog_trusted_task_nonnull`, `subprog_nullable_task_flavor`, `subprog_trusted_destroy`, `subprog_untrusted`, `subprog_void_untrusted`; entry programs check successful trusted propagation, rejection of NULL-or-nullable to nonnull, flavor matching, invalid release of non-refcounted trusted ptrs, tag-combination errors, and conversion between trusted/untrusted domains.
- Dependencies/integration: relies on test kfuncs from `bpf_kfuncs.h`, task ksyms `bpf_task_acquire/release`, CO-RE casts, and BTF task types from `vmlinux.h`.
- Risks/study notes: key distinction is verifier meaning of `__arg_trusted`, `__arg_nullable`, and `__arg_untrusted`. The file also shows that untrusted pointer parameters intentionally relax provenance/type matching compared with trusted ones.
