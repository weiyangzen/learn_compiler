# Research: sources/bpf-next/tools/perf/util/cap.c

Source group: `group-004548-aaa4cb547993`
Grouped report: `Docs/researches/groups/group-004548-aaa4cb547993_research.md`

## `sources/bpf-next/tools/perf/util/cap.c`
- Purpose: capability probing utility for perf, checking whether the current process has a specific Linux capability.
- Important symbols/config: `perf_cap__capable(int cap, bool *used_root)`; uses `_LINUX_CAPABILITY_VERSION_3` and retries `capget` when kernel adjusts header version.
- Dependencies: raw `syscall(SYS_capget)`, `geteuid`, Linux capability structs, and debug logging.
- Integration role: central helper for privilege-sensitive perf features that prefer capability checks over a blanket root check.
- Risks: fallback to `geteuid() == 0` loses per-capability precision; handling only versions 1 and 3 means behavior depends on kernel/userspace header compatibility; caller must pass non-NULL `used_root`.
- Study notes: the bit extraction logic switches to `data[1].effective` for capabilities >= 32 only when V3 is available.
