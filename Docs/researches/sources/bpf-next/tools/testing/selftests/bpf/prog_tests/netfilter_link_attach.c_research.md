# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/netfilter_link_attach.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/netfilter_link_attach.c`
- Purpose: exercises `bpf_program__attach_netfilter()` argument validation, successful link creation, duplicate attach rejection, destroy/reattach, and link-info introspection.
- Important symbols/config: `nf_hook_link_tests[]` encodes valid/invalid PF/hook/priority/flags combinations; `verify_netfilter_link_info()` checks `bpf_link_info.netfilter.*`.
- Dependencies/integration: uses `test_netfilter_link_attach.skel.h`, netfilter constants, and libbpf netfilter attach options.
- Risks/study notes: host-side contract is mostly about API validation and metadata reflection, not packet filtering behavior.
