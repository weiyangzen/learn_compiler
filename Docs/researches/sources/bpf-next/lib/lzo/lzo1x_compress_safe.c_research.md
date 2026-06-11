# Research: sources/bpf-next/lib/lzo/lzo1x_compress_safe.c

Source group: `group-003977-460d8d4e1807`
Grouped report: `Docs/researches/groups/group-003977-460d8d4e1807_research.md`

## `sources/bpf-next/lib/lzo/lzo1x_compress_safe.c`
Purpose: generates the bounds-checked LZO compressor variant by recompiling `lzo1x_compress.c` under different macros.

Important symbols/configuration:
- `#define LZO_SAFE(name) name##_safe` renames exported/internal functions.
- `#define HAVE_OP(x) ((size_t)(op_end - op) >= (size_t)(x))` activates actual output-capacity checks.

Dependencies:
- Includes `lzo1x_compress.c` directly; behavior is entirely driven by macro substitution.

Integration role:
- Produces `*_safe` compressor functions linked into `lzo_compress.o` per the Makefile.

Risks:
- This inclusion pattern means edits to `lzo1x_compress.c` affect both safe and unsafe variants; macro assumptions must stay compatible.
- Debugging can be confusing because source locations map to the shared implementation, not a separate file.

Study notes:
- Treat this file as build-time metaprogramming, not independent logic.
