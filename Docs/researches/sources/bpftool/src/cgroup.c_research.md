# Research: sources/bpftool/src/cgroup.c

Source group: `group-004685-4db316d046a3`
Grouped report: `Docs/researches/groups/group-004685-4db316d046a3_research.md`

## `sources/bpftool/src/cgroup.c`
- Purpose: implements `bpftool cgroup` subcommands for listing, tree-walking, attaching, and detaching BPF programs on cgroup hooks. It is the CLI layer over `bpf_prog_query[_opts]()`, `bpf_prog_attach()`, and `bpf_prog_detach2()`.
- Important symbols/config: `cgroup_attach_types[]` is the canonical attach-type scan set; `query_flags` switches between attached vs effective views via `BPF_F_QUERY_EFFECTIVE`; `parse_attach_type()` accepts both libbpf’s current attach-type strings and older bpftool-compatible prefixes from `bpf_attach_type_input_str()`. Output is dual-mode through `json_output/json_wtr`.
- Dependencies/integration: uses helpers from `main.h` and `common.c` (`p_err`, `get_prog_full_name`, `bpf_attach_type_input_str`), libbpf BTF APIs to resolve `attach_btf_name`, and `nftw()` plus `/proc/mounts` parsing for `tree`.
- Risks/study notes: fixed arrays of 1024 IDs/flags in query paths mean no retry if a cgroup has more attached programs; `libbpf_find_kernel_btf()` result is stored globally and never freed; tree walk re-calls that lookup per visited cgroup; unsupported attach types are tolerated via `EINVAL`, so failures can be partly hidden by design.
