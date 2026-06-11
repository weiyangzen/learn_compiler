# Research: sources/bpf-next/sound/hda/core/ext/stream.c

Source group: `group-004226-c94e55fa80f8`
Grouped report: `Docs/researches/groups/group-004226-c94e55fa80f8_research.md`

## `sources/bpf-next/sound/hda/core/ext/stream.c`
Purpose: extended-core stream management for decoupled host/link DMA and processing-pipeline stream control.

Important symbols/configuration:
- Host-setup entrypoint: `snd_hdac_ext_host_stream_setup()`.
- Apollo Lake special host setup: `snd_hdac_apl_host_stream_setup()`.
- Stream object lifecycle: `snd_hdac_ext_stream_init_all()`, `snd_hdac_ext_stream_free_all()`.
- Decoupling/control: `snd_hdac_ext_stream_decouple[_locked]()`, `snd_hdac_ext_stream_start/clear/reset/setup()`.
- Assignment APIs: `snd_hdac_ext_stream_assign/release()` and `snd_hdac_ext_cstream_assign()`.

Dependencies:
- Base `hdac_stream` APIs, PCI ID check for Apollo Lake, processing-pipeline capability presence (`bus->ppcap`).

Integration role:
- Extends normal stream assignment so a stream can be used as coupled, host-only, or link-only, with explicit decoupling state reflected into PP registers.

Risks:
- Stream assignment scans lists for first free/open slot; no fairness or topology awareness.
- Reset/setup helpers assume PP registers are accessible and properly initialized.
- Decoupling correctness depends on lock discipline; mixed host/link ownership is tracked by `opened` vs `link_locked`.

Study notes:
- The host/link split is the core concept here; read `snd_hdac_ext_stream_assign()` and `snd_hdac_ext_stream_release()` together.
