# Research: sources/bcc/libbpf-tools/opensnoop.c

Source group: `group-000067-e53338f5d387`
Grouped report: `Docs/researches/groups/group-000067-e53338f5d387_research.md`

## `sources/bcc/libbpf-tools/opensnoop.c`
- **Purpose:** Userspace decoder for open-family syscall events with filtering, optional duration, extended fields, name substring filtering, and optional caller symbolization.
- **Important symbols/configuration:** `env` maps CLI flags to rodata filters and output controls. `handle_event()` copies perf/ring data into a stack-local `struct event` for alignment safety, does user-space comm substring filtering, decodes fd/error, and optionally uses blazesym on the two captured caller addresses. `main()` also disables unsupported `open`/`openat2` tracepoints per architecture/kernel.
- **Dependencies/integration/risks:** Depends on `opensnoop.skel.h`, repo buffer/BTF helpers, `path_helpers.h`, and optional `blazesym`. Integration is standard libbpf skeleton orchestration with printing. Risks/study notes: there is duplicated filtering split across kernel and user space (`name` only in user space); `struct event` contains an unused `ts`; and full-path rendering depends on best-effort cwd snapshots, not kernel-resolved final paths after lookup.
