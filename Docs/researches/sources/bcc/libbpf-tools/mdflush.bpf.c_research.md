# Research: sources/bcc/libbpf-tools/mdflush.bpf.c

Source group: `group-000067-e53338f5d387`
Grouped report: `Docs/researches/groups/group-000067-e53338f5d387_research.md`

## `sources/bcc/libbpf-tools/mdflush.bpf.c`
- **Purpose:** eBPF producer for `mdflush`, tracing `md_flush_request` and emitting one event per flush request.
- **Important symbols/configuration:** Defines `events` as a `BPF_MAP_TYPE_PERF_EVENT_ARRAY`; exports both `fentry/md_flush_request` and `kprobe/md_flush_request` variants for kernel capability fallback; each handler fills `struct event` with `pid`, `comm`, and disk name via `get_gendisk(bio)` and `BPF_CORE_READ_STR_INTO`.
- **Dependencies/integration/risks:** Depends on CO-RE headers, `core_fixes.bpf.h`, and ABI in `mdflush.h`. Integration is simple: user space disables one probe flavor, attaches the other, and reads perf events. Risk is duplicated logic across the two probe bodies and dependence on `get_gendisk()` from the unseen compatibility layer.
