# Research: sources/bpf-next/drivers/iio/multiplexer/iio-mux.c

Source group: `group-001958-4dcff0620bef`
Grouped report: `Docs/researches/groups/group-001958-4dcff0620bef_research.md`

## `sources/bpf-next/drivers/iio/multiplexer/iio-mux.c`
- Purpose/integration: platform IIO “fan-out” driver that presents multiple synthetic child channels by switching a hardware mux and forwarding reads/writes to a single parent IIO channel.
- Key symbols/config: `struct mux` stores the `mux_control`, parent `iio_channel`, generated `iio_chan_spec`s, per-child ext-info caches, and optional settle delay. `mux_probe()` reads a `channels` string array from firmware, allocates one child per non-empty label, clones parent `ext_info` handlers, and registers a new direct-mode IIO device. `iio_mux_select()` performs the mux switch and replays cached ext-info state when moving between children.
- Risks/study notes: ext-info caching is the tricky ABI piece; child-local writable attributes are preserved in software and replayed onto the parent each time a path is selected. This means out-of-band changes to the real parent channel can desynchronize cached child state. The driver assumes `parent->channel` is the representative template for all forwarded accesses.
