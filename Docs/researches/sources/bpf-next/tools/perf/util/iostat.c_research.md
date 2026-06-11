# Research: sources/bpf-next/tools/perf/util/iostat.c

Source group: `group-004555-805eeb81e261`
Grouped report: `Docs/researches/groups/group-004555-805eeb81e261_research.md`

## `sources/bpf-next/tools/perf/util/iostat.c`
Provides weak default stubs for iostat support when no platform-specific implementation is linked. The global `iostat_mode` defaults to `IOSTAT_NONE`; most hooks either no-op or return `-1`, and `iostat_parse()` emits a user-facing unsupported-platform error. Integration role is link-time fallback so callers can invoke a stable API without ifdefs. Risk is low, but behavior depends on weak symbol override rules at build/link time.
