# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn30/dcn30_resource.h

Source group: `group-001441-e2c6525b7ab9`
Grouped report: `Docs/researches/groups/group-001441-e2c6525b7ab9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn30/dcn30_resource.h`
- Purpose: public header for the DCN3.0 resource backend and its extended validation/bandwidth helper surface.
- Important symbols/config: `TO_DCN30_RES_POOL()` cast helper and externs for `dcn3_0_ip` / `dcn3_0_soc`.
- API surface: exports creation, bandwidth validation, DML pipe/writeback population, WM/DLG calculation, SOC-for-WM updates, post-blend 3D LUT acquire/release, MCIF arbitration helpers, stream-to-context addition, bandwidth bounding-box updates, and FAMS/mclk-switch support helpers.
- Integration role: this header exposes far more generation-specific policy than earlier headers, reflecting that DCN3 callers need direct access to validation, watermark, and firmware-assisted memory-clock logic.
- Dependencies: only `core_types.h`, but signatures expose DML and clock-bandwidth types from the wider display stack.
- Risks/study notes: the large API surface couples external code to DCN3 bandwidth internals and firmware-policy decisions; the exported FAMS and bounding-box functions are especially stateful and should be treated as part of the validation pipeline, not standalone utilities.
