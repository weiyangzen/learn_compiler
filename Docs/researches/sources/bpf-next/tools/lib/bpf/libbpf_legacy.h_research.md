# Research: sources/bpf-next/tools/lib/bpf/libbpf_legacy.h

Source group: `group-004427-1fb88b2982ce`
Grouped report: `Docs/researches/groups/group-004427-1fb88b2982ce_research.md`

## `sources/bpf-next/tools/lib/bpf/libbpf_legacy.h`
- Purpose: compatibility header for discouraged or deprecated libbpf APIs retained for older applications.
- Important symbols/configuration: `enum libbpf_strict_mode`, `libbpf_set_strict_mode()`, `libbpf_get_error()`, `DECLARE_LIBBPF_OPTS`, and legacy getter wrappers like `bpf_program__get_type()` and `bpf_map__get_pin_path()`.
- Dependencies: Linux BPF UAPI plus `libbpf_common.h`.
- Integration role: keeps pre-1.0 migration code building and running, even though comments say strict mode no longer has effect as of libbpf 1.0+.
- Risks: semantics are intentionally reduced. `libbpf_get_error()` is explicitly discouraged because it now just reflects `errno` for `NULL` returns and can be wrong if `errno` changed.
- Study notes: the comments are the key content here; they document the behavioral transition from older ERR_PTR-style APIs and pre-1.0 strictness flags to the newer NULL+`errno` model.
