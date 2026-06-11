# Research: sources/bpf-next/include/soc/fsl/qe/qmc.h

Source group: `group-003846-a6d6b1b550c9`
Grouped report: `Docs/researches/groups/group-003846-a6d6b1b550c9_research.md`

## `sources/bpf-next/include/soc/fsl/qe/qmc.h`
Public management API for QE QMC channels. It exposes phandle lookup helpers, channel lifetime (`get`/`put`), mode/info queries, timeslot mask get/set, parameter programming (`struct qmc_chan_param`), async write/read submission with completion callbacks, and start/stop/reset control.

Integration role is the client-facing abstraction for QMC channels, hiding lower-level QE/UCC details. Risks are callback lifetime management, DMA buffer ownership, and mode-specific semantics for read completion flags (only meaningful in HDLC mode). Study note: the header is deliberately opaque about `struct qmc_chan`, signaling a managed object model.
