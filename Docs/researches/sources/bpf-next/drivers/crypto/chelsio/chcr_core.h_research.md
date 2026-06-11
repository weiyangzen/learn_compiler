# Research: sources/bpf-next/drivers/crypto/chelsio/chcr_core.h

Source group: `group-001233-702daade05e1`
Grouped report: `Docs/researches/groups/group-001233-702daade05e1_research.md`

## `sources/bpf-next/drivers/crypto/chelsio/chcr_core.h`
Core shared definitions for CHCR: device/driver state containers (`chcr_driver_data`, `chcr_dev`, `uld_ctx`), the generic work-request envelope (`struct chcr_wr`), queue sizing helpers, and exported cross-file APIs. Key configuration includes detach timing/retry constants, minimum WR-length macros (`CIP_WR_MIN_LEN`, `HASH_WR_MIN_LEN`), `sgl_len()`, and `padap()` for recovering the parent adapter from `chcr_dev`. It depends on Chelsio hardware/ULD headers and is the narrow interface between transport/device management and per-algorithm code. Study note: understanding `struct chcr_wr` and `uld_ctx` is necessary before following any request-building logic in `chcr_algo.c`.
