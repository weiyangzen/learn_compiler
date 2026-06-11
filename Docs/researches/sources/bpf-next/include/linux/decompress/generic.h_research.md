# Research: sources/bpf-next/include/linux/decompress/generic.h

Source group: `group-003752-be80242591e1`
Grouped report: `Docs/researches/groups/group-003752-be80242591e1_research.md`

## `sources/bpf-next/include/linux/decompress/generic.h`
- Purpose: common abstraction for decompressor entry points plus compression-method autodetection.
- Important symbols/config: `typedef decompress_fn`, detailed contract comment for `inbuf`, `fill`, `flush`, `outbuf`, `posp`, and `decompress_method()`.
- Dependencies/integration: shared by gzip/xz/lz4/lzma/lzo/zstd/bzip2 wrappers and preboot/initramfs loaders.
- Risks/study notes: the long comment is the real API spec. Callers must distinguish “all input preloaded” (`len != 0`, `fill == NULL`) from streaming mode (`len == 0`). Buffer sizing expectations are decompressor-specific and intentionally delegated to `XXX_IOBUF_SIZE` conventions.
