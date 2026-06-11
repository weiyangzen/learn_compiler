# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/efx_channels.h

Source group: `group-002644-fde9f5f5b6d7`
Grouped report: `Docs/researches/groups/group-002644-fde9f5f5b6d7_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/efx_channels.h`
- Purpose: exports the Siena channel/interrupt/NAPI management surface.
- Important symbols: probe/remove/enable/disable interrupt APIs, channel setup/teardown APIs, eventq start/stop, reallocation, and global interrupt/RSS tunables.
- Dependencies: consumers include core driver setup, ethtool ringparam handling, reset paths, and self-test logic.
- Integration role: this is the boundary between generic lifecycle code (`efx.c`, `efx_common.c`) and the channel/event implementation.
- Risks/study notes: header is small, but every exported function participates in lifecycle ordering; call sites should be read alongside this file to understand when queues exist vs are only configured.
