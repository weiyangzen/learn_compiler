# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_struct_ops_module.c

Source group: `group-004588-2d7aae2a85ac`
Grouped report: `Docs/researches/groups/group-004588-2d7aae2a85ac_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_struct_ops_module.c`
- Purpose: broad libbpf struct_ops/module integration test covering load-time struct_ops wiring, zeroed-field validation, callback nulling, forgotten callbacks, incompatible signatures, detach semantics, and unsupported ops.
- Key symbols: `check_map_info()` inspects `btf_vmlinux_id` and expects BTF object name `bpf_testmod`; `attach_ops_and_check()` attaches a struct_ops map and verifies `test_1_result`/`test_2_result`; several skeletons cover specialized cases.
- Execution path: `test_struct_ops_load()` customizes `testmod_1` fields before load, disables unused autoload/autocreate, checks map info, and attaches two maps expecting different `test_2_result`s. Other subtests validate rejected non-zeroed extension fields, allowed signature mismatch, nulling out supported callbacks, diagnostic logging for forgotten callbacks, and EPOLLHUP after `bpf_link__detach()`.
- Dependencies/integration: uses kernel module `bpf_testmod` BTF identity, libbpf log capture, epoll on link FDs, and multiple companion skeletons.
- Risks/study notes: this file mixes positive and negative libbpf contract tests; it is especially useful for studying how struct_ops map contents drive auto-loading and error reporting.
