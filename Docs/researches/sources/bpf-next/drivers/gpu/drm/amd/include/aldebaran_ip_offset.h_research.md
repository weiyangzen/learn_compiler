# Research: sources/bpf-next/drivers/gpu/drm/amd/include/aldebaran_ip_offset.h

Source group: `group-001452-c9f29e5cf6e7`
Grouped report: `Docs/researches/groups/group-001452-c9f29e5cf6e7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/aldebaran_ip_offset.h`
Purpose: generated SoC address map for Aldebaran IP blocks, exposing base offsets by IP, instance, and segment.

Important symbols/configuration: `MAX_INSTANCE` is `7`, `MAX_SEGMENT` is `6`. `struct IP_BASE_INSTANCE` and `struct IP_BASE` hold segment arrays. The file publishes both structured tables (`ATHUB_BASE`, `CLK_BASE`, `GC_BASE`, `NBIO_BASE`, `UMC_BASE`, `VCN_BASE`, `XGMI*`, etc.) and flattened per-slot macros like `GC_BASE__INST0_SEG2`.

Dependencies: only C data declarations/macros plus `__maybe_unused`.

Integration role: low-level register tooling and ASIC-specific code can derive actual MMIO/SMN register bases without hardcoding offsets in logic. The dual representation suggests both programmatic lookup and preprocessor-based inclusion paths are supported.

Risks: the data is large, repetitive, and effectively hand-opaque; any generator/source mismatch would silently misaddress hardware. The structured constants and macro copies must stay consistent. Zero-filled instance/segment slots appear to encode “not present”, so consumers must not treat zero as a valid base.

Study notes: the visible blocks cover many subsystems beyond graphics core, including fabric, IO, SDMA, MMHUB, MP0/MP1, UMC, VCN, WAFL, and XGMI, which makes this header a central topology description rather than executable logic.
