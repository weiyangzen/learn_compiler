# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn302/dcn302_fpu.h

Source group: `group-001405-52b077ae470b`
Grouped report: `Docs/researches/groups/group-001405-52b077ae470b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dcn302/dcn302_fpu.h`
- Purpose: declaration header for DCN302 bounding-box initialization and update.
- Important symbols: `dcn302_fpu_init_soc_bounding_box()` and `dcn302_fpu_update_bw_bounding_box()`.
- Dependencies: relies on external display-core struct definitions.
- Integration role: gives DCN302 platform code access to the FPU-contained DML setup path.
- Risks: no WM/DLG calculation entry is declared here, so callers must know which generic path consumes the updated DML instance.
- Study notes: compared with DCN301/DCN31 headers, this is intentionally minimal because the file only owns SoC/IP table maintenance.
