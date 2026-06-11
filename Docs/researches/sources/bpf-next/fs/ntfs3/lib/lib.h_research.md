# Research: sources/bpf-next/fs/ntfs3/lib/lib.h

Source group: `group-003636-560543c4ae5d`
Grouped report: `Docs/researches/groups/group-003636-560543c4ae5d_research.md`

## `sources/bpf-next/fs/ntfs3/lib/lib.h`
- Purpose: minimal public interface for NTFS3’s optional XPRESS and LZX decompressor modules.
- Exposed API: allocator/free/decompress triplets for `xpress_decompressor` and `lzx_decompressor`.
- Integration role: lets other NTFS3 code use decompression without depending on private struct layouts from the implementation files.
- Dependencies: only includes `linux/types.h`; all concrete types stay opaque.
- Risks/study notes: no versioning or feature flags here, so ABI is purely intra-kernel-source; the header is simple but indicates the decompression subsystem is designed for reusable stateful decoders rather than stateless one-shot helpers.
