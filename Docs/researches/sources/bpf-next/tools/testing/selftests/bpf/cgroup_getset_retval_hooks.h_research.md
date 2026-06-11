# Research: sources/bpf-next/tools/testing/selftests/bpf/cgroup_getset_retval_hooks.h

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/cgroup_getset_retval_hooks.h`
- Purpose: declarative list of cgroup/socket hook sites for some external `BPF_RETVAL_HOOK` macro expansion.
- Important symbols: one macro invocation per hook, e.g. `ingress`, `sock_create`, `bind4`, `getsockopt`, `sock_release`.
- Dependencies/integration: this file only makes sense when included with `BPF_RETVAL_HOOK` predefined by another translation unit.
- Risks/study notes: it is effectively a data table encoded in preprocessor form; changing hook order or defaults affects all includers.
