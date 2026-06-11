# Research: sources/bpf-next/drivers/gpu/drm/bridge/cadence/cdns-mhdp8546-hdcp.h

Source group: `group-001615-2219647882ab`
Grouped report: `Docs/researches/groups/group-001615-2219647882ab_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/cadence/cdns-mhdp8546-hdcp.h`
- Purpose: HDCP protocol constants, status decoding helpers, payload structs, and exported entry points.
- Important symbols/config: receiver/status sizes, error extraction macros, opcode enums, content-type enums, pairing/public-key structs, `cdns_mhdp_hdcp_enable()/disable()/init()`.
- Dependencies/integration: built on `cdns-mhdp8546-core.h`; consumed only by HDCP implementation and core enable/disable paths.
- Risks/study notes: header reflects firmware mailbox ABI, so enum/order changes would be firmware-facing breakage.
