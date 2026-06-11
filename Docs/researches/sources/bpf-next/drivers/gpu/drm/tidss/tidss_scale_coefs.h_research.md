# Research: sources/bpf-next/drivers/gpu/drm/tidss/tidss_scale_coefs.h

Source group: `group-001814-7f134f8ca6a4`
Grouped report: `Docs/researches/groups/group-001814-7f134f8ca6a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_scale_coefs.h`
- Purpose: scaler coefficient type and selector declaration.
- Important symbols/config: `struct tidss_scale_coefs` packs `c2/c1/c0` taps in the exact shape expected by the register writer.
- Dependencies/integration: shared solely with DISPC scaler code.
- Risks/study notes: data layout mirrors register programming, so changing tap counts would cascade into hardware write logic.
