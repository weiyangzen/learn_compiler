# Research: sources/bpf-next/lib/zlib_inflate/infutil.c

Source group: `group-003989-f459927230c7`
Grouped report: `Docs/researches/groups/group-003989-f459927230c7_research.md`

## `sources/bpf-next/lib/zlib_inflate/infutil.c`
- Convenience helper for one-shot decompression of a raw deflate/gzip payload into a caller buffer using the kernel inflate API and dynamically allocated workspace.
- Main symbol is `zlib_inflate_blob()`; dependencies are slab/vmalloc allocators, errno values, and the public inflate API.
- Risks are API-contract oriented: it assumes the gzip header is already stripped and converts non-`Z_STREAM_END` outcomes to `-EINVAL`, so callers get a simplified but lossy error model.
