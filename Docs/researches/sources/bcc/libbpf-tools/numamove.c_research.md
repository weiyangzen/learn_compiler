# Research: sources/bcc/libbpf-tools/numamove.c

Source group: `group-000067-e53338f5d387`
Grouped report: `Docs/researches/groups/group-000067-e53338f5d387_research.md`

## `sources/bcc/libbpf-tools/numamove.c`
- **Purpose:** Userspace reporter for NUMA migration count and total latency per second.
- **Important symbols/configuration:** Selects among `migrate_misplaced_folio`/`page` and fentry/kprobe variants based on runtime capability; requires BPF BSS mmap support (`obj->bss`). The main loop prints and resets `obj->bss->num` and `obj->bss->latency` once per second via `__atomic_exchange_n`.
- **Dependencies/integration/risks:** Depends on `numamove.skel.h` and `trace_helpers.h`. It mostly acts as capability selection plus formatted polling. Risks are limited: output is aggregate-only, signal handling is SIGINT-only, and there is a typo in an error message (“skelect”), but behavior is straightforward.
