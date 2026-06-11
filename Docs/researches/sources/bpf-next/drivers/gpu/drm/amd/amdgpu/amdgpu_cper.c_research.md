# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_cper.c

Source group: `group-001321-4f3e2903f879`
Grouped report: `Docs/researches/groups/group-001321-4f3e2903f879_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_cper.c`
Purpose: builds and stores CPER records for AMDGPU RAS/ACA error reporting, including fatal UE records, runtime CE/DE records, and bad-page-threshold records.

Important symbols/configuration:
- GUID constants map AMDGPU record classes to CPER notify/section types: `MCE`, `CMC`, `BOOT`, `CRASHDUMP`, `RUNTIME`.
- `amdgpu_cper_entry_fill_hdr()` populates CPER header metadata, timestamps, record/platform/creator IDs, severity, notify type, and record length.
- Section fillers: `amdgpu_cper_entry_fill_fatal_section`, `amdgpu_cper_entry_fill_runtime_section`, `amdgpu_cper_entry_fill_bad_page_threshold_section`.
- `amdgpu_cper_alloc_entry()` sizes allocations from macros in the header based on CPER type and section count.
- Record generators: `amdgpu_cper_generate_ue_record`, `amdgpu_cper_generate_bp_threshold_record`, `amdgpu_cper_generate_ce_records`.
- In-memory storage uses a pseudo ring via `amdgpu_cper_ring_write()` plus helper parsing `amdgpu_cper_is_hdr()` / `amdgpu_cper_ring_get_ent_sz()` to avoid splitting/overwriting records blindly.
- `amdgpu_cper_init()` enables the feature only for supported SR-IOV/RAS/ACA cases and initializes an `amdgpu_ring` with custom funcs.

Dependencies:
- CPER structures/macros from `amd_cper.h`, ACA bank data from `amdgpu_aca.h`, ring infrastructure from `amdgpu_ring`.
- Kernel time/date helpers and list iteration for bank lists.

Integration role:
- Bridges internal ACA/RAS events into standard CPER-formatted payloads and writes them into a ring buffer managed inside `adev->cper`.
- Enables later retrieval/consumption by firmware, RAS, or userspace-facing plumbing elsewhere.

Risks:
- On errors after allocation/fill, some paths return without freeing the allocated CPER buffer.
- `record_id` and other fixed-size string formatting intentionally truncate; any format change must preserve ABI expectations.
- Ring overwrite logic is subtle; correctness depends on CPER headers being detectable at wrap boundaries.
- `amdgpu_cper_fini()` resets `adev->cper.wptr`, while writes mostly use `ring_buf.wptr`; worth checking the owning struct layout elsewhere.

Study notes:
- Start with `amdgpu_cper_generate_ce_records()` to understand the CE/DE aggregation model.
- Then inspect the ring write path; it is custom and more important than the header filling mechanics.
