# Research: sources/bpf-next/drivers/soundwire/cadence_master.h

Source group: `group-003297-9cae8f258f4b`
Grouped report: `Docs/researches/groups/group-003297-9cae8f258f4b_research.md`

## `sources/bpf-next/drivers/soundwire/cadence_master.h`
Purpose: Cadence private header defining driver context structures and exported library APIs. Important symbols: `struct sdw_cdns`, `struct sdw_cdns_pdi`, `struct sdw_cdns_streams`, `struct sdw_cdns_dai_runtime`, `bus_to_cdns()`, and prototypes for init, IRQ, PM, stream, config-update, and BRA/BPT helpers. Dependencies: ALSA SoC headers and internal `bus.h`.

Integration role: the shape of `struct sdw_cdns` explains shared state used across Cadence helpers: embedded `sdw_bus`, response FIFO buffer, completions, work items, PDI bookkeeping, and interrupt-status serialization. Study notes: `response_buf` size deliberately exceeds nominal FIFO depth by two entries because hardware may report RX availability above capacity; `ip_offset` abstracts version-dependent IP register windows.
