# Research: sources/bpf-next/drivers/accessibility/speakup/speakup_dectlk.c

Source group: `group-001017-0d2a5e708d89`
Grouped report: `Docs/researches/groups/group-001017-0d2a5e708d89_research.md`

## `sources/bpf-next/drivers/accessibility/speakup/speakup_dectlk.c`
- Purpose: driver for DECtalk Express synthesizers with indexing support and explicit flush/XON/XOFF handling.
- Important symbols/config: `synth_dectlk`; voice/pitch/inflection vars plus `default_pitch`/`default_vol` arrays; incoming-byte parser `read_buff_add`; index retrieval `get_index`; wait queue `flush`; `soft` state `xoff`, `in_escape`, `is_flushing`.
- Dependencies: tty transport ops, shared buffer/var helpers, read-all indexing in core code via `indexing.command = "[:in re %d ] "`.
- Integration role: richer DEC-family driver that supports asynchronous flush acknowledgement and sentence indexing, enabling `read_all_doc` behavior in `main.c`.
- Risks: flushing uses separate `flush_lock` and wait queue coordination on control byte `0x01`; missed control bytes can stall or desynchronize flush behavior; index parsing accumulates digit streams in-band.
- Study notes: core `VOICE` handling can reset default pitch/vol via the arrays attached here.
