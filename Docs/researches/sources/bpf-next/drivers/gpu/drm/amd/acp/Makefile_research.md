# Research: sources/bpf-next/drivers/gpu/drm/amd/acp/Makefile

Source group: `group-001317-93165e496d8c`
Grouped report: `Docs/researches/groups/group-001317-93165e496d8c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/acp/Makefile`
This make fragment only defines `AMD_ACP_FILES := $(AMDACPPATH)/acp_hw.o`, implying the actual object aggregation is done by a parent AMDGPU makefile using shared variables/macros. Integration role is therefore declarative rather than standalone build output. Risk/study note: if searching for why ACP code is or is not linked, this file alone is insufficient; you must find the parent make logic that consumes `AMD_ACP_FILES`.
