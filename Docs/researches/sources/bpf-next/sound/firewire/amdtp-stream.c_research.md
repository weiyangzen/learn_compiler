# Research: sources/bpf-next/sound/firewire/amdtp-stream.c

Source group: `group-004214-4c7f90a8a739`
Grouped report: `Docs/researches/groups/group-004214-4c7f90a8a739_research.md`

## `sources/bpf-next/sound/firewire/amdtp-stream.c`
- Purpose: generic AMDTP/IEC61883-6 stream engine, handling stream/domain lifecycle, packet scheduling, CIP header generation/parsing, sequence replay, PCM period accounting, and FireWire isochronous context callbacks.
- Important symbols: `amdtp_stream_init()/destroy()/set_parameters()/start()/stop()`, `amdtp_domain_init()/add_stream()/start()/stop()`, packet processors (`process_rx_packets()`, `process_tx_packets()`), descriptor generation (`generate_rx_packet_descs()`, `generate_tx_packet_descs()`), and queue/callback helpers.
- Dependencies/integration: underpins `amdtp-am824.c`; depends on FireWire ISO APIs, ALSA PCM runtime constraints, the local tracepoint header, and a domain model where one output stream becomes the IRQ target for cross-stream synchronization.
- Risks/study notes: this is concurrency-heavy code spanning IRQ callbacks, workqueues, waitqueues, and PCM user-context flushes; cycle-count arithmetic and flag-driven protocol variants are subtle; `amdtp_domain_start()` requires at least one `AMDTP_OUT_STREAM`, so pure-capture domains are not supported by this implementation.
