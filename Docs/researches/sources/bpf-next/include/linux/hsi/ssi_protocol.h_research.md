# Research: sources/bpf-next/include/linux/hsi/ssi_protocol.h

Source group: `group-003761-805f7e474c15`
Grouped report: `Docs/researches/groups/group-003761-805f7e474c15_research.md`

## `sources/bpf-next/include/linux/hsi/ssi_protocol.h`
- Purpose: small protocol helper API for SSI/SSIP slave support layered on HSI clients.
- Important symbols: no-op inline `ssip_slave_put_master()`, plus declarations for `ssip_slave_get_master`, start/stop TX, reset event, running-state query, and wake-test control.
- Dependencies/integration: includes `linux/hsi/hsi.h`; this is an add-on protocol contract rather than core HSI.
- Risks: asymmetry is visible: `put_master()` is empty while `get_master()` is external, so reference/lifetime rules must be defined entirely by implementation.
- Study notes: treat this as a narrow protocol shim for master/slave coordination.
