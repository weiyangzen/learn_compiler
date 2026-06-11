# Research: sources/bpf-next/drivers/gpu/drm/amd/include/vangogh_ip_offset.h

Source group: `group-001579-7c3774ab46eb`
Grouped report: `Docs/researches/groups/group-001579-7c3774ab46eb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/vangogh_ip_offset.h`
Purpose: static hardware-description header for AMD Van Gogh IP block base offsets. It encodes per-IP, per-instance, per-segment base addresses as both typed data (`struct IP_BASE`) and flattened preprocessor constants (`FOO_BASE__INSTx_SEGy`), so low-level DRM/AMDGPU register code can compute block-relative MMIO/register addresses without hardcoding numbers locally.

Important symbols/configuration:
- `MAX_INSTANCE` = `8`, `MAX_SEGMENT` = `6`: fixed table dimensions used everywhere in the file.
- `struct IP_BASE_INSTANCE { unsigned int segment[MAX_SEGMENT]; }` and `struct IP_BASE { struct IP_BASE_INSTANCE instance[MAX_INSTANCE]; } __maybe_unused;`: generic container for an IP block’s address layout. `__maybe_unused` is a kernel attribute macro supplied elsewhere.
- `static const struct IP_BASE ..._BASE`: one constant table per hardware block, including `ACP`, `ATHUB`, `CLK`, `DF`, `DCN`, `DPCS`, `FCH`, `FUSE`, `GC`, `HDP`, `ISP`, `MMHUB`, `MP0/1/2`, `NBIO`, `OSSSYS`, `PCIE0`, `SMUIO`, `THM`, `UMC`, `USB`, `VCN`.
- The data shape is sparse: most blocks only populate `instance[0]`, while some expose multiple instances (`CLK`, `UMC`, `USB`, `SMUIO`).
- The macro layer mirrors the struct data exactly, e.g. `NBIO_BASE__INST0_SEG0 ... SEG5`, enabling consumers that need compile-time constants rather than table indexing.

Dependencies:
- Relies only on C declarations and the external kernel macro `__maybe_unused`.
- No functions, no includes, no generated logic visible here; this is a pure data header.
- Semantic dependency is on downstream register-definition code knowing what each “segment” index means for each IP block; that mapping is not documented in this file.

Integration role:
- Likely included by ASIC-specific register access code or auto-generated register headers for Van Gogh.
- Supports two integration styles at once: typed table lookup via `IP_BASE` objects and macro-based address composition in preprocessor-heavy register definitions.
- Duplicate tables for `DCN_BASE`/`DPCS_BASE`, `NBIO_BASE`/`PCIE0_BASE`, and `MP0_BASE`/`MP1_BASE` suggest distinct logical subsystems that currently share the same underlying base map.

Risks:
- This is highly manual/generated-looking data with large duplication, so copy/paste drift is the main maintenance hazard.
- `unsigned int` assumes all offsets fit 32 bits; true for visible values, but it hardcodes width expectations into the ABI of the table structure.
- Zero-filled unused entries make absence implicit; consumers must distinguish valid zero offsets from “not present”.
- No inline documentation explains segment semantics, provenance of the numbers, or whether paired blocks with identical values are intentionally locked together.

Study notes:
- Treat this as an address catalog, not behavior.
- When tracing a specific IP block, first identify whether the consumer uses the struct constants or the macros.
- Repeated-value pairs are worth checking in consuming code because they may indicate aliasing, reuse, or separate register namespaces over the same base window.
- Multi-instance blocks (`CLK`, `UMC`, `USB`, `SMUIO`) are the most relevant places to study iteration/indexing logic in downstream code.
