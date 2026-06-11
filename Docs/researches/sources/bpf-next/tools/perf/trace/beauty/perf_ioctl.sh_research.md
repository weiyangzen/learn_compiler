# Research: sources/bpf-next/tools/perf/trace/beauty/perf_ioctl.sh

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/perf_ioctl.sh`
Scrapes `perf_event.h` for `PERF_EVENT_IOC_*` command numbers and emits the name array used by `ioctl.c`. It is small but regex-sensitive, especially because the pattern keys on the `'$'` ioctl type encoding embedded in macro text.
