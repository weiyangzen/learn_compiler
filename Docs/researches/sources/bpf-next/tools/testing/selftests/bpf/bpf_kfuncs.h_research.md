# Research: sources/bpf-next/tools/testing/selftests/bpf/bpf_kfuncs.h

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/bpf_kfuncs.h`
- Purpose: declarations for BPF kfuncs not covered by the standard helper headers, especially dynptr, AF_UNIX address mutation, TCP reqsk assignment, keyring, and xattr helpers.
- Important symbols: `bpf_dynptr_from_*`, `bpf_dynptr_slice[_rdwr]`, `bpf_dynptr_adjust/clone`, `bpf_sock_addr_set_sun_path`, `bpf_sk_assign_tcp_reqsk`, `bpf_rdonly_cast`, key lookup/verify functions, and dentry xattr getters/setters.
- Dependencies/integration: intended for BPF C programs; most declarations are `__ksym` and many are `__weak`, so availability is kernel-dependent.
- Risks/study notes: this is purely a declaration surface. Callers must still handle verifier rules and runtime absence of weak kfuncs.
