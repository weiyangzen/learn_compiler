# Research: sources/bcc/libbpf-tools/btf_helpers.h

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/btf_helpers.h`
- Purpose/role: public interface for BTF fallback setup/cleanup.
- Key points: only exposes `ensure_core_btf(struct bpf_object_open_opts *)` and `cleanup_core_btf(...)`; integration is via libbpf open options. Study note: callers must use the same `open_opts` object through load/destroy so cleanup can remove the temp BTF path.
