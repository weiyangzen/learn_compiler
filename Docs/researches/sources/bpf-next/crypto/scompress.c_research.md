# Research: sources/bpf-next/crypto/scompress.c

Source group: `group-000973-646696b157fc`
Grouped report: `Docs/researches/groups/group-000973-646696b157fc_research.md`

## `sources/bpf-next/crypto/scompress.c`
Purpose: core implementation of the synchronous compression frontend and async bridge to `acomp`. Important symbols: per-CPU `scomp_scratch` pages for copying non-virt sources, `crypto_init_scomp_ops_async()` which wraps an `scomp` algorithm as `acomp`, and `scomp_acomp_comp_decomp()` which handles virt/non-virt source and destination mappings plus stream locking. Dependencies: `compress.h`, `crypto/internal/scompress.h`, per-CPU/workqueue APIs, scatterwalk helpers, and acomp stream management. Integration role: subsystem plumbing used by algorithm files like `lz4.c`, `lzo.c`, etc. Risks/study notes: non-virt multi-page/highmem handling is restricted and can return `-ENOSYS`; scratch allocation is lazy and shared, so CPU-hot-path contention matters.
