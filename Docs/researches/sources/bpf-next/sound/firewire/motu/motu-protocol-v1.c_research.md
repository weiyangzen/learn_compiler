# Research: sources/bpf-next/sound/firewire/motu/motu-protocol-v1.c

Source group: `group-004217-80e9bb9ff7fd`
Grouped report: `Docs/researches/groups/group-004217-80e9bb9ff7fd_research.md`

## `sources/bpf-next/sound/firewire/motu/motu-protocol-v1.c`
- Purpose: Model-specific register protocol for first-generation MOTU devices (`828`, `896`): clock rate/source control, fetch-mode switching, and packet-format detection.
- Important symbols: Register maps at `0x0b00`/`0x0b14`; `snd_motu_protocol_v1_get/set_clock_rate()`, `...get_clock_source()`, `...switch_fetching_mode()`, `...cache_packet_formats()`. Specs `snd_motu_spec_828`/`_896` define fixed PCM chunks and protocol version.
- Dependencies: Raw register I/O via `snd_motu_transaction_read/write()`, endian conversion, and `snd_motu_spec` identity checks.
- Integration role: Backend used through `motu.h` inline dispatchers so higher layers stay protocol-agnostic.
- Risks: Hard-coded bit interpretations are device-specific and brittle; `switch_fetching_mode_828()` sleeps 100 ms as a timing workaround; unsupported models return `-ENXIO`, so spec selection must be exact.
- Study notes: Packet format caching starts from fixed chunk tables, then adds optical channels when interface mode indicates ADAT instead of SPDIF.
