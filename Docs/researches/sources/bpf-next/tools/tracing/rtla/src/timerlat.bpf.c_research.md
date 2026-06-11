# Research: sources/bpf-next/tools/tracing/rtla/src/timerlat.bpf.c

Source group: `group-004678-c8cc3038d406`
Grouped report: `Docs/researches/groups/group-004678-c8cc3038d406_research.md`

## `sources/bpf-next/tools/tracing/rtla/src/timerlat.bpf.c`
- Purpose: kernel-side BPF program for timerlat histogram/summary collection and threshold-triggered stop signaling.
- Important symbols/config: per-CPU hist maps `hist_irq/thread/user`, summary maps, single-value `stop_tracing`, ring buffer `signal_stop_tracing`, program-array `bpf_action`, RO-data params (`bucket_size`, `entries`, thresholds, `aa_only`).
- Dependencies/integration: attached to `tp/osnoise/timerlat_sample`; userspace reads maps and ring buffer via `timerlat_bpf.c`; optional tail-call action is loaded from a separate BPF program.
- Risks/study notes: summary updates are skipped entirely in `aa_only`; bucket overflow increments summary overflow but does not record into hist; ring-buffer map is declared with `max_entries = 1`, which is unusual for `BPF_MAP_TYPE_RINGBUF` and worth verifying against kernel/libbpf expectations.
