# Research: sources/bpf-next/net/bpf/bpf_dummy_struct_ops.c

Source group: `group-004037-9cd33206c466`
Grouped report: `Docs/researches/groups/group-004037-9cd33206c466_research.md`

## `sources/bpf-next/net/bpf/bpf_dummy_struct_ops.c`
- Purpose: dummy `struct_ops` backend used to test BPF struct-ops attachment, verifier behavior, and `test_run` execution against synthetic callbacks.
- Important symbols: global registration object `bpf_bpf_dummy_ops`; `bpf_struct_ops_test_run()` is the main entry for invoking attached programs through a generated trampoline; `bpf_dummy_ops_btf` caches module BTF.
- Argument handling: `dummy_ops_init_args()` imports userspace `ctx_in` as raw `u64` arguments plus optional state object. `check_test_run_args()` validates nullability against BTF/verifier metadata via `ctx_arg_info`.
- Execution path: builds a temporary `bpf_tramp_link`, prepares trampoline image with `bpf_struct_ops_prepare_trampoline()`, marks it executable via `arch_protect_bpf_trampoline()`, then calls into it through `dummy_ops_call_op()`.
- Verifier hooks: `bpf_dummy_verifier_ops` delegates generic context access checks to `bpf_tracing_btf_ctx_access()` and restricts BTF struct writes to `bpf_dummy_ops_state` bounds in `bpf_dummy_ops_btf_struct_access()`. `bpf_dummy_ops_check_member()` rejects attaching sleepable progs to non-sleepable members.
- Registration model: stub implementation functions in `__bpf_bpf_dummy_ops` define the member signatures; `late_initcall(bpf_dummy_struct_ops_init)` registers the struct-ops family.
- Risks/study notes: this file is test infrastructure but uses real trampoline/link machinery, so lifetime and ownership details matter. Note the explicit `bpf_prog_inc()`/`bpf_link_put()` balance and the dependence on BTF member names/types for validation.
