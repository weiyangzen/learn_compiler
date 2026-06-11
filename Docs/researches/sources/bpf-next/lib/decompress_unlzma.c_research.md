# Research: sources/bpf-next/lib/decompress_unlzma.c

Source group: `group-003968-70edf319f575`
Grouped report: `Docs/researches/groups/group-003968-70edf319f575_research.md`

## `sources/bpf-next/lib/decompress_unlzma.c`
- Purpose: small LZMA decompressor using an embedded range coder and probability model implementation.
- Important symbols: range coder `struct rc`, output `struct writer`, decoder state `struct cstate`, packed `struct lzma_header`, and core routines `rc_*`, `process_bit0`, `process_bit1`, `unlzma`.
- Dependencies/configuration: uses `<linux/decompress/mm.h>` allocators; `STATIC/PREBOOT` changes wrapper symbol exposure.
- Integration role: reads the LZMA properties/header, allocates the probability table based on `lc/lp`, drives literal and match/repetition decoding, and writes either to an in-memory dictionary/output buffer or through a flush callback.
- Risks/study notes: validity checks are mostly structural and bounds-based; dictionary wraparound semantics differ depending on whether flushing is active, so writer behavior is a key study point.
