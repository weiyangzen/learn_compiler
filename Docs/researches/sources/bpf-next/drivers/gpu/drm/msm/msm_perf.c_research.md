# Research: sources/bpf-next/drivers/gpu/drm/msm/msm_perf.c

Source group: `group-001721-b580c0d6f210`
Grouped report: `Docs/researches/groups/group-001721-b580c0d6f210_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/msm_perf.c`
- Purpose: debugfs performance sampler that streams periodic GPU busy/perfcounter data to userspace.
- Build/config: only compiled under `CONFIG_DEBUG_FS`.
- Important symbols: `struct msm_perf_state` stores open/read state and a small output buffer; `wait_sample()` enforces a `HZ/4` sample period; `refill_buf()` prints either a header row or a sampled data row using `msm_gpu_perfcntr_sample()`.
- File operations: `perf_open()` ensures single-open semantics and starts GPU perf counters; `perf_read()` blocks until data is available and refills as needed; `perf_release()` stops sampling.
- Integration role: lightweight profiling surface for `/sys/kernel/debug/dri/<minor>/perf`, driven by `msm_gpu_perfcntr_*()` in `msm_gpu.c`.
- Risks/study notes: single-reader only; sampling is serialized by `read_lock`; output format is plain text and intended for human/tools tailing rather than a stable machine ABI.
