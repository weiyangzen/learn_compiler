# Research: sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/hdcp_psp.c

Source group: `group-001451-d5a37d44cf3b`
Grouped report: `Docs/researches/groups/group-001451-d5a37d44cf3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/hdcp_psp.c`
- Purpose: bridge between the display driver’s HDCP module and AMD PSP trusted applications for topology management, session lifecycle, and HDCP cryptographic message preparation/validation.
- Important symbols: topology helpers `add/remove_display_to/from_topology_v2/v3`; HDCP1 entry points `mod_hdcp_hdcp1_*`; HDCP2 entry points `mod_hdcp_hdcp2_*`; internal `hdcp2_message_init` prepares shared-memory message descriptors.
- Dependencies: `struct psp_context`, TA shared-memory structs from `hdcp_psp.h`, `psp_hdcp_invoke`, `psp_dtm_invoke`, mutex-protected PSP contexts, and live display/link metadata from `mod_hdcp`.
- Integration role: this is the secure-world boundary; execution code calls here to create sessions, validate receiver certs/H'/L'/receiver ID lists, generate outgoing protocol frames, and enable stream encryption.
- Risks/study notes: firmware ABI and shared-buffer layout are critical; nearly every function mutates shared PSP memory under mutex and copies fixed-size blobs, so size mismatches or unsynchronized ABI changes would be high-impact.
