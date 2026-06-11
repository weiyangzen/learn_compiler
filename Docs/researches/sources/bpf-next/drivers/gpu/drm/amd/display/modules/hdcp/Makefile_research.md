# Research: sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/Makefile

Source group: `group-001450-51a253b146ad`
Grouped report: `Docs/researches/groups/group-001450-51a253b146ad_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/Makefile`
Purpose: build manifest for the HDCP module.

Important symbols/configuration: builds `hdcp_ddc.o`, `hdcp_log.o`, `hdcp_psp.o`, `hdcp.o`, `hdcp1_execution.o`, `hdcp1_transition.o`, `hdcp2_execution.o`, `hdcp2_transition.o`.

Dependencies/integration: adds the HDCP state machine, DDC IO, logging, and PSP-backed crypto/session pieces into AMD display build.

Risks: none in logic.

Study notes: only a subset of those implementation files is visible here, so some protocol actions are declared but not inspectable.
