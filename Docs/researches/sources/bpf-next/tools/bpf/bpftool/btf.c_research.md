# Research: sources/bpf-next/tools/bpf/bpftool/btf.c

Source group: `group-004415-670c3ad71113`
Grouped report: `Docs/researches/groups/group-004415-670c3ad71113_research.md`

## `sources/bpf-next/tools/bpf/bpftool/btf.c`
- Purpose: implements `bpftool btf` commands for listing BTF objects and dumping BTF in raw or generated C form.
- Important symbols/functions: `dump_btf_type()` pretty-prints each BTF kind in plain or JSON output; `dump_btf_c()` emits `vmlinux.h`-style C declarations plus kfunc prototypes; `sort_btf_c()` stabilizes dump order via `struct sort_datum` ranking/name/disambiguation hashes; `merge_btf_files()` combines multiple split BTF files against a base and deduplicates them.
- Dependencies: libbpf BTF/object APIs, `json_writer`, shared CLI helpers from `main.h`, and kernel BTF queries (`bpf_btf_get_fd_by_id`, `bpf_prog_get_info_by_fd`, etc.).
- Integration role: core metadata/introspection command set inside bpftool; also supports bootstrap codegen workflows through C-format dumps.
- Risks/study notes: supports many source modes (`id`, `prog`, `map`, `file`) and root type filtering, so argument-path interactions are the main complexity; module BTF handling depends on a correct base BTF and can fail subtly if `-B`/sysfs base resolution is wrong.
