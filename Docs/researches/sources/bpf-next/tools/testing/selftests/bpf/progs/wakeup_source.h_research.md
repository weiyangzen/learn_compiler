# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/wakeup_source.h

Source group: `group-004602-c6323a0418c9`
Grouped report: `Docs/researches/groups/group-004602-c6323a0418c9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/wakeup_source.h`
- Purpose: shared ABI header describing a wakeup-source event record for BPF/user-space exchange.
- Key symbols: `WAKEUP_NAME_LEN` and `struct wakeup_event_t` with counters, time fields, and fixed-size `name`.
- Dependencies/integration: plain C header, no helper usage; field layout stability matters if consumed across program/userspace boundaries.
- Risks/study notes: all integer widths are explicit except `unsigned long`, so cross-arch size assumptions deserve attention if reused outside the current test context.
