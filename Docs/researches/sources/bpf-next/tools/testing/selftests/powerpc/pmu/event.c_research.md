# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/event.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event.c`
Purpose: small userspace wrapper around `perf_event_open` and common perf event lifecycle/reporting. Key symbols: `perf_event_open()`, `event_init*()`, `event_open*()`, `event_{enable,disable,reset,read,report}()`; important config is `read_format = PERF_FORMAT_TOTAL_TIME_ENABLED | PERF_FORMAT_TOTAL_TIME_RUNNING`, and sampling init sets `sample_period=1000`, `sample_type=PERF_SAMPLE_REGS_INTR`, `disabled=1`. Integration role: common backend for most PMU selftests. Risks/study notes: callers must fill extra sampling fields like `sample_regs_intr` themselves; `event_read()` assumes kernel read layout exactly matches `event.result`; error handling is simple and does not preserve detailed errno context beyond `perror`.
