# Research: sources/bpf-next/drivers/crypto/hisilicon/zip/zip_crypto.c

Source group: `group-001236-3c02ba9bd5c1`
Grouped report: `Docs/researches/groups/group-001236-3c02ba9bd5c1_research.md`

## `sources/bpf-next/drivers/crypto/hisilicon/zip/zip_crypto.c`
Purpose: Linux `acomp` binding for the HiSilicon ZIP hardware, currently exporting async `deflate` and `lz4` compression with fallback behavior.

Important symbols/configuration: `struct hisi_zip_ctx` owns two queue-pair contexts (`COMP` and `DECOMP`); `struct hisi_zip_req` tracks per-request SGL mappings and request ID; `hisi_zip_sqe_ops` abstracts SQE formatting; `hisi_zip_acomp_deflate` and `hisi_zip_acomp_lz4` are the registered algorithms. Runtime parameter `sgl_sge_nr` sizes the hardware SGL pool.

Dependencies: `acompress` crypto API, DMA mapping, scatterlists, the shared SGL helper layer in `sgl.c`, and the ZIP QM allocation helpers from `zip_main.c`.

Integration role: this is the request execution layer for the ZIP PCI driver. `zip_main.c` registers algorithms globally, while this file creates per-TFM QPs, builds SQEs, submits them, and completes requests through the async compression API.

Risks: decompression support is asymmetric: `deflate` uses hardware for both directions, but `lz4` decompression is forced to fallback (`hisi_zip_decompress`). The init path silently switches the context to software fallback on hardware/QP allocation failure, so registered algorithms may exist without actual offload. Queue-resource management is bitmap-based and bounded by SQ depth; `-EAGAIN` is the backpressure signal.

Study notes: trace `hisi_zip_acompress()` / `hisi_zip_adecompress()` into `hisi_zip_do_work()` and `hisi_zip_acomp_cb()`. The request lifetime is compact and easier to study than SEC’s, but SQE semantics rely on `dw7/dw9/dw26/dw27` masks.
