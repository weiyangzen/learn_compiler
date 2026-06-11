# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_utils.h

Source group: `group-001417-82563c466081`
Grouped report: `Docs/researches/groups/group-001417-82563c466081_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_utils.h`
- Purpose: public declarations for the DML2 utility layer.
- Important symbols: APIs for copying config fragments, extracting clocks/watermarks, calculating RQ/DLG params, DET allocation/verification, stereo detection, and DC resource construction hooks.
- Dependencies: includes `os_types.h` and `dml2_dc_types.h`, plus many forward declarations for DC/DML structs.
- Integration role: this header exposes the post-validation helper surface used by the wrapper and resource-management code.
- Risks: several declared functions (`dml2_dc_construct_pipes`, `dml2_predict_pipe_split`, `dml2_build_mapped_resource`) are not in the visible source subset, so correctness here depends on external implementation consistency.
- Study notes: comments are useful because they document intended call sequencing around DML validation/programming.
