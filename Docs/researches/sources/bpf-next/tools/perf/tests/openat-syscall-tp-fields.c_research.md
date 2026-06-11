# Research: sources/bpf-next/tools/perf/tests/openat-syscall-tp-fields.c

Source group: `group-004538-117c0162377f`
Grouped report: `Docs/researches/groups/group-004538-117c0162377f_research.md`

## `sources/bpf-next/tools/perf/tests/openat-syscall-tp-fields.c`
- Purpose: validates raw-sample field extraction for the `sys_enter_openat` tracepoint, specifically the `flags` field.
- Key symbols: configures an mmap-backed evlist with `raw_samples = true`, emits one `openat(AT_FDCWD, "/etc/passwd", O_RDONLY | O_DIRECTORY)`, parses samples via `evsel__parse_sample`, and reads `flags` through `evsel__intval`.
- Dependencies/integration: covers tracepoint format decoding, raw sample parsing, mmap polling, and the field accessor layer perf uses for dynamic tracepoint fields.
- Risks/study notes: it polls only a few times before failing and exits on the first matching sample; non-sample records are ignored but still counted in `nr_events`.
