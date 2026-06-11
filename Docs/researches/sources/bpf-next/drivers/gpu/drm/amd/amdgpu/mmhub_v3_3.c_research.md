# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v3_3.c

Source group: `group-001352-abc599e23d42`
Grouped report: `Docs/researches/groups/group-001352-abc599e23d42_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/mmhub_v3_3.c`
Purpose: MMHUB v3.3/v3.4 implementation with added client-ID variants, standalone walker setup, and TLS enablement. Important symbols: three client maps (`mmhub_client_ids_v3_3`, `_v3_3_1`, `_v3_4`) selected by `amdgpu_ip_version()`; `mmhub_v3_3_get_invalidate_req()` defaults `flush_type` to `1` when zero; `mmhub_v3_3_print_l2_protection_fault_status()` special-cases CID `0x140` as `UMSCH`; `mmhub_v3_3_init_saw_regs()` programs standalone walker state; `mmhub_v3_3_enable_tls()` pokes DAGB L1TLB registers directly. Dependencies: SOC15/MMHUB headers, IP version macros, shared MMHUB client-info init. Integration role: bridges multiple close IP revisions in one file and extends plain GART setup with SAW/TLS features. Risks: mixed support matrix in one source raises regression risk; direct magic-register writes for TLS are opaque; SAW/TLS sequencing looks mandatory but undocumented here. Study notes: compare this with v3.0.x to isolate the new hardware concepts: dynamic client table selection, standalone walker, and TLS enablement.
