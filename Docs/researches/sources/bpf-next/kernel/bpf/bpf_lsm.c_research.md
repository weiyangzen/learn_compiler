# Research: sources/bpf-next/kernel/bpf/bpf_lsm.c

Source group: `group-003899-0c333a2e6bfa`
Grouped report: `Docs/researches/groups/group-003899-0c333a2e6bfa_research.md`

## `sources/bpf-next/kernel/bpf/bpf_lsm.c`
- Purpose: wires BPF into Linux Security Module hooks, validates LSM attach targets, exposes LSM-specific helpers, and defines verifier/runtime policy for BPF LSM programs.
- Important symbols/configuration: the first `LSM_HOOK` macro block emits weak no-op hook shims `bpf_lsm_*`; multiple `BTF_SET_START/END` sets classify hooks as attachable, disabled, current-cgroup based, locked/unlocked sockopt-capable, sleepable, untrusted, or boolean-returning; `bpf_lsm_verify_prog()` enforces GPL compatibility and allowed attach points; `bpf_lsm_func_proto()` selects helper availability by attach type and hook kind.
- Dependencies: depends on BTF metadata, verifier logging, tracing helper dispatch, cgroup-BPF shims, local storage helpers (`inode_storage`, `sk_storage`), IMA hashing, and socket option helper variants gated by networking config.
- Integration role: this is the central policy layer for `BPF_PROG_TYPE_LSM`. It maps attach BTF IDs to execution shims, constrains helpers to safe contexts, and tells the verifier what return ranges and context accesses are valid.
- Risks: hook safety is encoded through BTF ID sets, so omissions or stale classifications can over-permit or under-permit helpers; `bpf_get_attach_cookie()` assumes `current->bpf_ctx` is a `bpf_trace_run_ctx`; helper availability for `setsockopt`/`getsockopt` is subtle and depends on both hook lock state and `expected_attach_type == BPF_LSM_CGROUP`.
- Study notes: the code distinguishes three trust axes: attachability, sleepability, and “trusted” vs “untrusted” hooks. Return-value validation is also hook-class aware: some hooks are strict boolean, most are `0` or negative errno, and void hooks have no range.
