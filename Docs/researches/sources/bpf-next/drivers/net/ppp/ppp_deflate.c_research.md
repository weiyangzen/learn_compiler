# Research: sources/bpf-next/drivers/net/ppp/ppp_deflate.c

Source group: `group-002703-3266af937140`
Grouped report: `Docs/researches/groups/group-002703-3266af937140_research.md`

## `sources/bpf-next/drivers/net/ppp/ppp_deflate.c`
Purpose: adapter between zlib Deflate and PPP’s compressor ABI for CCP-negotiated packet compression.

Important symbols/configuration:
- `struct ppp_deflate_state` wraps zlib `z_stream`, sequence number, negotiated window size, MRU, debug, and accumulated `compstat`.
- `z_comp_alloc` / `z_decomp_alloc` validate CCP options and allocate zlib workspaces.
- `z_compress()` emits PPP header + `PPP_COMP` + 2-byte sequence, then deflates packet payload with protocol compression awareness.
- `z_decompress()` validates sequence numbers, reconstructs the PPP header, inflates payload, and infers 1-byte vs 2-byte protocol field.
- Two compressor registrations exist: `CI_DEFLATE` and `CI_DEFLATE_DRAFT`.

Dependencies:
- `linux/zlib.h`, `vmalloc`, PPP compression ABI.
- Registration hooks from `ppp_generic.c`.

Integration role:
- Generic PPP uses this as a pluggable CCP compressor/decompressor; the module self-registers both RFC and draft protocol IDs.

Risks:
- Stateful sequence-number synchronization is mandatory.
- The decompressor uses a one-byte initial output probe to determine protocol field width; wrong assumptions here would corrupt framing.
- Output buffer sizing differs slightly for compression vs decompression and depends on PPP header semantics.

Study notes:
- `z_incomp()` matters for keeping inflate history aligned when uncompressed frames arrive.
- Compressor intentionally returns `0` for incompressible packets rather than forcing expansion.
