# Research: sources/bpf-next/drivers/gpu/drm/amd/include/vega20_ip_offset.h

Source group: `group-001580-b34f504aa73c`
Grouped report: `Docs/researches/groups/group-001580-b34f504aa73c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/vega20_ip_offset.h`
- Purpose: Vega20 equivalent of the IP offset map, expanded to `MAX_INSTANCE 6` and `MAX_SEGMENT 6`.
- Important symbols/configuration:
  - `struct IP_BASE` itself is marked `__maybe_unused`; most instances are not.
  - Major block tables: `ATHUB_BASE`, `CLK_BASE`, `GC_BASE`, `NBIO_BASE`, `UVD_BASE`, `VCE_BASE`, `RSMU_BASE`, etc.
  - `UVD_BASE` uses instance 1 / segment 1 (`0x00009000`), unlike most blocks that only populate instance 0.
- Dependencies:
  - Same implicit dependency on kernel definitions for `__maybe_unused`.
  - Designed to pair with ASIC register headers and PM/display/media IP code that interpret these base numbers.
- Integration role: family-specific address indirection for Vega20 register programming, especially where one logical IP spans several segment bases.
- Risks:
  - Same type-name collision problem as other offset headers.
  - Visible inconsistency: the `VCE_BASE` struct initializer intentionally uses `0x00007E00` with a comment about reusing `vce_4_0` headers, but the macro `VCE_BASE__INST0_SEG0` is `0x00008800`. Code using struct data vs macros could observe different offsets.
  - `MP0_BASE` and `MP1_BASE` are identical here; any code assuming distinct base ranges would be wrong.
- Study notes:
  - `CLK_BASE` packs six segment values into `instance[0]`, whereas Vega10 spread clock bases across instances; users must not assume one family’s layout pattern applies to another.
  - Compared with Vega10, this file appears more curated for compatibility hacks, especially around VCE/UVD.
