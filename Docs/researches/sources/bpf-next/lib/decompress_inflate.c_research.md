# Research: sources/bpf-next/lib/decompress_inflate.c

Source group: `group-003968-70edf319f575`
Grouped report: `Docs/researches/groups/group-003968-70edf319f575_research.md`

## `sources/bpf-next/lib/decompress_inflate.c`
- Purpose: gzip/deflate wrapper around the kernel zlib inflate implementation.
- Important symbols: `__gunzip`, wrapper `gunzip` or `__decompress`, `nofill`, and the gzip header parsing/stream loop.
- Dependencies/configuration: in `STATIC` mode it directly includes zlib inflate source files (and optionally DFLTCC sources); linked mode includes zlib headers and `<linux/decompress/inflate.h>`.
- Integration role: validates gzip magic/method, skips the fixed header plus optional filename, initializes `z_stream`, repeatedly fills input and flushes output, and reports consumed input via `pos`.
- Risks/study notes: only a minimal subset of gzip header features is handled here; when `flush == NULL`, output size is treated as effectively unbounded unless caller supplies `out_len` in preboot mode.
