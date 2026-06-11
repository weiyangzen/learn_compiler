# Research: sources/bpf-next/sound/xen/xen_snd_front.c

Source group: `group-004412-36d466d05757`
Grouped report: `Docs/researches/groups/group-004412-36d466d05757_research.md`

## `sources/bpf-next/sound/xen/xen_snd_front.c`
- Purpose: XenBus-facing frontend driver core. It issues backend stream operations, manages frontend/backend state transitions, and coordinates ALSA/event-channel setup and teardown.
- Important symbols/configuration: request helpers `be_stream_prepare_req`, `be_stream_do_io`, `be_stream_wait_io`; exported stream APIs `xen_snd_front_stream_*`; XenBus callbacks `sndback_changed`, `xen_drv_probe/remove`, module init/exit.
- Dependencies: XenBus/Xen ring APIs, page-grant shared buffer support, xen sound protocol headers, local ALSA/config/event-channel modules.
- Integration role: provides the synchronous request/response RPC layer used by ALSA callbacks, and drives lifecycle: config parse -> event-channel creation/publication -> ALSA card init.
- Risks: request path serializes with mutexes and waits up to `VSND_WAIT_BACK_MS`; backend stalls surface as timeouts. Remove path polls backend state manually because normal XenBus callbacks stop arriving, so teardown is best-effort rather than fully event-driven.
- Study notes: the XenBus state machine in `sndback_changed()` is the central control-flow entry point.
