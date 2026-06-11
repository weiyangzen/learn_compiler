# Research: sources/bcc/libbpf-tools/fsslower.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/fsslower.c`
- Purpose/role: filesystem-specific userspace loader/attacher for the generic slow-op tracer, with optional CSV output and duration limit.
- Key points: `fs_configs[]` provides per-filesystem concrete function names; attach strategy mirrors `fsdist` with fentry-preferred or manual kprobes; `print_headers`/`handle_event` format human or CSV output. Risks/study notes: the semantics of `BYTES` for `F_FSYNC` come from `end - start` rather than a syscall return value, and alias-based filesystem selection can hide the need for explicit `-t`.
