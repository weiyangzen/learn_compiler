# Research: sources/bpf-next/drivers/gpu/drm/bridge/cadence/cdns-mhdp8546-core.h

Source group: `group-001615-2219647882ab`
Grouped report: `Docs/researches/groups/group-001615-2219647882ab_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/cadence/cdns-mhdp8546-core.h`
- Purpose: shared constants, mailbox opcodes, register definitions, state structs, and platform interfaces for the MHDP8546 stack.
- Important symbols/config: extensive DP/framer/PHY register macros, mailbox IDs/opcodes, `struct cdns_mhdp_link/host/sink/display_fmt`, `enum mhdp_hw_state`, `struct mhdp_platform_ops`, `struct cdns_mhdp_device`, and `cdns_mhdp_wait_for_sw_event()`.
- Dependencies/integration: consumed by core, HDCP, and J721E wrapper; embeds DRM bridge/AUX/connector state and workqueues.
- Risks/study notes: `cdns_mhdp_device` centralizes many concurrency domains (`mbox_mutex`, `link_mutex`, `start_lock`, workqueues), so lock ordering matters when extending behavior.
