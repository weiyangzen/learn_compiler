# Research: sources/bpf-next/net/ieee802154/trace.h

Source group: `group-004062-093acc01d559`
Grouped report: `Docs/researches/groups/group-004062-093acc01d559_research.md`

## `sources/bpf-next/net/ieee802154/trace.h`
- Purpose: defines trace events for cfg802154/rdev operations around PHY, WPAN device, scanning, channel/power/security-related configuration, and return codes.
- Important symbols: reusable field/print macros `WPAN_PHY_*`, `WPAN_DEV_*`, `WPAN_CCA_*`; event classes `wpan_phy_only_evt`, `802154_le16_template`, `802154_wdev_template`; concrete `TRACE_EVENT`s like `802154_rdev_add_virtual_intf`, `802154_rdev_set_channel`, `802154_rdev_trigger_scan`, `802154_rdev_associate`, `802154_rdev_return_int`.
- Dependencies: `tracepoint.h`, `cfg802154.h`, and trace include machinery via `TRACE_INCLUDE_PATH .` / `TRACE_INCLUDE_FILE trace`.
- Integration role: provides observability for cfg802154 driver op entry/argument capture and outcome logging, likely used by wrappers in rdev operation code.
- Risks: printed fields are mostly scalar snapshots; if higher-level semantics change, trace compatibility expectations matter. Event names starting with `802154_...` are unusual but valid in kernel trace macros.
- Study notes: the trace schema shows which driver operations the subsystem considers important enough to instrument; it is a good map of cfg802154 control-plane operations even without reading the callers.
