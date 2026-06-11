# Research: sources/bpf-next/crypto/acompress.c

Source group: `group-000968-168301b0aeb6`
Grouped report: `Docs/researches/groups/group-000968-168301b0aeb6_research.md`

## `sources/bpf-next/crypto/acompress.c`
Implements the asynchronous compression (`acomp`) type and the adapter layer between virtual-buffer requests, scatterlist requests, synchronous fallback requests, and per-CPU stream contexts.

Key symbols: `crypto_acomp_type`, `crypto_acomp_init_tfm()`, `crypto_acomp_compress()/decompress()`, request chaining helpers (`acomp_save_req`, `acomp_reqchain_done`, `acomp_do_req_chain`), stream helpers (`crypto_acomp_alloc_streams`, `_crypto_acomp_lock_stream_bh`), and walk helpers (`acomp_walk_*`). The file also exposes registration APIs for `acomp_alg`.

Dependencies include `crypto/internal/acompress.h`, scatterwalk, workqueues, per-CPU storage, and `compress.h`. It integrates both native async acomp algorithms and shims for sync compression via fallback requests and SG wrapping of virt buffers.

Risks/study notes: on-stack requests are explicitly rejected for async transforms (`-EAGAIN`). Request mutation during virt/SG conversion means completion-path restoration is critical. The per-CPU stream allocator lazily fills contexts via workqueue, so callers can temporarily fall back to the first possible CPU’s stream.
