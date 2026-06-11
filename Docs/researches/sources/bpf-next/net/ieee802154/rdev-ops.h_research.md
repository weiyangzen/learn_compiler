# Research: sources/bpf-next/net/ieee802154/rdev-ops.h

Source group: `group-004061-f7e421913dd7`
Grouped report: `Docs/researches/groups/group-004061-f7e421913dd7_research.md`

## `sources/bpf-next/net/ieee802154/rdev-ops.h`
Thin wrapper layer around `cfg802154_ops`, adding tracepoints and some capability checks before invoking driver methods. Key symbols are the `rdev_*` inline helpers for interface creation, PHY/channel/CCA/power setters, scan/beacon/association operations, and experimental LLSEC hooks. Dependencies are `core.h`, `trace.h`, and driver ops layout from `cfg802154.h`; integration-wise this is the call gateway from nl802154/control code to hardware drivers. Study note: because these are inlines, they are the best map of expected driver surface and which operations are optional vs mandatory.
