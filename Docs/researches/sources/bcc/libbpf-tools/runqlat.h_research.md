# Research: sources/bcc/libbpf-tools/runqlat.h

Source group: `group-000069-ea1c25ec6120`
Grouped report: `Docs/researches/groups/group-000069-ea1c25ec6120_research.md`

## `sources/bcc/libbpf-tools/runqlat.h`
Purpose: shared ABI header between userspace and eBPF for run-queue latency histograms.

Important symbols/configuration:
- `TASK_COMM_LEN` fixed at 16, matching kernel task comm size.
- `MAX_SLOTS` is 26, defining the log2 histogram width.
- `struct hist` contains `slots[MAX_SLOTS]` and a cached `comm`.

Dependencies:
- Uses fixed-width BPF-friendly types (`__u32`).

Integration role:
- Included by both `runqlat.bpf.c` and `runqlat.c`; layout must stay stable for map value decoding.

Risks:
- Histogram capacity is fixed; latencies above the top bucket collapse into the last slot.
- `comm` is only a label snapshot, not a stable identity.

Study notes:
- The structure is intentionally minimal because it is used as a BPF map value.
