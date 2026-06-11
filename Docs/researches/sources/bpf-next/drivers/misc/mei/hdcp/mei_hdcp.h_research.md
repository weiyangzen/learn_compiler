# Research: sources/bpf-next/drivers/misc/mei/hdcp/mei_hdcp.h

Source group: `group-002307-5e9e799bdfa9`
Grouped report: `Docs/researches/groups/group-002307-5e9e799bdfa9_research.md`

## `sources/bpf-next/drivers/misc/mei/hdcp/mei_hdcp.h`
Purpose: minimal local header for the HDCP MEI client.

Important symbols/configuration:
- Only includes `<drm/display/drm_hdcp.h>`.

Dependencies:
- Entire API surface is inherited from DRM headers.

Integration role:
- Placeholder include point for the C file.

Risks:
- No local abstractions; all structure coupling is external.

Study notes:
- This file exists mainly for local include consistency.
