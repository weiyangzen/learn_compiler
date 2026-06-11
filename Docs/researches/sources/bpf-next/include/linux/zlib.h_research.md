# Research: sources/bpf-next/include/linux/zlib.h

Source group: `group-003824-6ed8a4e44876`
Grouped report: `Docs/researches/groups/group-003824-6ed8a4e44876_research.md`

## `sources/bpf-next/include/linux/zlib.h`
- Purpose: kernel-adapted zlib API for deflate/inflate with preallocated workspace requirements and a few kernel-specific additions.
- Important symbols: `z_stream` is the central state object with input/output cursors, totals, checksum, `state`, and a required caller-provided `workspace`; status/flush constants mirror zlib with kernel-specific `Z_PACKET_FLUSH`; helper macros `zlib_deflateInit` and `zlib_inflateInit` map to the `Init2` variants.
- Kernel-specific differences: comments say memory allocation is performed in advance; `zlib_inflateIncomp()` is added for incompressible data insertion; `zlib_inflate_blob()` provides a utility one-shot unpack helper.
- Workspace API: `zlib_deflate_workspacesize()` and `zlib_inflate_workspacesize()` tell callers how much storage to place in `stream->workspace` before init. `deflateBound()` gives a worst-case compressed size estimate.
- Main API surface: `zlib_deflate*`, `zlib_inflate*`, reset/end functions, optional DFLTCC query (`zlib_deflate_dfltcc_enabled()`), and advanced `Init2` entry points.
- Dependencies: builds on `linux/zconf.h`; otherwise this is mostly a contract header with extensive embedded documentation from zlib.
- Risks: this is not stock userspace zlib behavior. Callers must supply workspace correctly, obey flush semantics, and handle the kernel-only variants. The stream comment still references `zalloc`/`zfree`, but those fields are absent from the visible `z_stream`, so readers should treat some inherited documentation as partially stale relative to this kernelized API.
- Study notes: focus on the actual visible ABI, not every copied comment. The key kernel adaptation is “workspace-first” operation instead of allocator callbacks embedded in the stream.
