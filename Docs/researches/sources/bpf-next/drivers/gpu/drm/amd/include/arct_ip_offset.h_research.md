# Research: sources/bpf-next/drivers/gpu/drm/amd/include/arct_ip_offset.h

Source group: `group-001452-c9f29e5cf6e7`
Grouped report: `Docs/researches/groups/group-001452-c9f29e5cf6e7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/arct_ip_offset.h`
Purpose: generated IP base-address map for the Arcturus-family ASIC, analogous to the Aldebaran offset header but with `MAX_INSTANCE` set to `8`.

Important symbols/configuration: `struct IP_BASE_INSTANCE`, `struct IP_BASE`, and many `static const struct IP_BASE` tables for blocks such as `ATHUB`, `CLK`, `GC`, `MMHUB`, `NBIF0`, `PCIE0`, `SDMA0-7`, `UMC`, `UVD`, `DBGU_IO`, and `RSMU`. Flattened macros mirror each table entry (`*_BASE__INSTx_SEGy`).

Dependencies: `__maybe_unused` and the C preprocessor.

Integration role: a hardware-topology description layer used by lower-level register access code to convert logical IP/instance/segment references into actual base offsets for this ASIC family.

Risks: same duplication risk as other generated offset headers: table and macro copies must remain in sync. Presence is encoded by zeros, so consumers must handle sparse instances safely. Some blocks expose notably different segment layouts than other ASICs, so code must not assume a universal segment meaning.

Study notes: compared with Aldebaran, this map exposes more SDMA instances and uses `NBIF0_BASE` instead of `NBIO_BASE`, reinforcing that these headers are ASIC-specific, not interchangeable.
