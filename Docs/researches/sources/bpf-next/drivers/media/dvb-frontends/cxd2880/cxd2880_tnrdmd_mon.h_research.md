# Research: sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_mon.h

Source group: `group-002109-586360a2d23a`
Grouped report: `Docs/researches/groups/group-002109-586360a2d23a_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_mon.h`
Header for common monitor primitives. It declares RF level and internal CPU status readers for both primary and diversity-sub contexts. This is a small but important dependency of the integration layer and standard-specific monitor code. Study note: the separation between “common monitor” and per-standard monitor mirrors the control-layer split and keeps standard-independent telemetry centralized.
