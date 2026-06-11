# Research: sources/bpf-next/include/media/dvbdev.h

Source group: `group-003826-e345f79e0413`
Grouped report: `Docs/researches/groups/group-003826-e345f79e0413_research.md`

## `sources/bpf-next/include/media/dvbdev.h`
Purpose: DVB device-core registration and lifetime API for adapters and per-function device nodes. Important symbols: `struct dvb_adapter`, `struct dvb_device`, registration/unregistration helpers, generic open/release/ioctl wrappers, media-controller helpers, and legacy module-attach helpers (`dvb_attach`, `dvb_detach`, `dvb_module_probe`). Dependencies: Linux device/filesystem/poll/list infrastructure plus optional media-controller and I2C integration. Risks/study notes: this is the core lifecycle boundary for many subsystems; pay attention to refcounted `dvb_device`, negative-open-counter semantics (`readers`/`writers`/`users`), and the coexistence of modern probe helpers with deprecated runtime symbol attachment.
