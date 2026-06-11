# Research: sources/bpf-next/drivers/crypto/hisilicon/sec2/sec.h

Source group: `group-001235-950dd80d8d7a`
Grouped report: `Docs/researches/groups/group-001235-950dd80d8d7a_research.md`

## `sources/bpf-next/drivers/crypto/hisilicon/sec2/sec.h`
- Purpose: shared header for the QM-backed SEC2 driver, defining per-request/per-queue/per-context state and SEC2-specific SGL/request buffer layouts.
- Important symbols: `struct sec_alg_res` holds per-queue DMA scratch resources; `struct sec_hw_sge` / `sec_hw_sgl` define SEC2 hardware SGL format; `struct sec_req` is the central request object combining SQE payload, buffer mappings, cipher/AEAD substate, flags, and linkage; `struct sec_req_op` is the request-type vtable; `struct sec_ctx` and `sec_qp_ctx` tie crypto contexts to `hisi_qp` queues.
- Dependencies/integration: directly depends on generic QM (`linux/hisi_acc_qm.h`) and SEC crypto definitions from `sec_crypto.h`; the driver is clearly built on top of generic QM queue-pair allocation rather than the legacy standalone queue engine.
- ABI/binary relevance: SGL structs are aligned to `SEC_SGL_ALIGN_SIZE`; request union includes `struct sec_sqe` / `sec_sqe3`, implying hardware-version-specific SQE formats defined elsewhere; `enum sec_cap_type` and `enum sec_cap_table_type` model capability register semantics.
- Risks: many fields are DMA addresses and embedded hardware records, so ownership/lifetime bugs will be subtle; request object mixes cipher and AEAD paths in one union-heavy structure; half-queue split between encrypt/decrypt (`hlf_q_num`) means scheduling bugs could skew capacity.
- Study notes: this header shows SEC2’s architecture: generic QM transport underneath, request-op polymorphism above, and explicit fallback support in cipher/auth contexts.
