# Research: sources/bpf-next/include/rdma/iba.h

Source group: `group-003843-6f20bc42aec9`
Grouped report: `Docs/researches/groups/group-003843-6f20bc42aec9_research.md`

## `sources/bpf-next/include/rdma/iba.h`
- Purpose: generic bitfield access helpers for InfiniBand Architecture packet/MAD layouts.
- Important symbols: `_iba_get{8,16,32,64}`, `_iba_set{8,16,32,64}`, `IBA_GET`, `IBA_SET`, `IBA_GET_MEM`, `IBA_SET_MEM`, and the field-description macros `IBA_FIELD*_LOC`, `IBA_FIELD_BLOC`, `IBA_FIELD_MLOC`.
- Dependencies: uses `linux/bitfield.h` for `FIELD_GET/PREP`, endian helpers, and `get_unaligned/put_unaligned` for 64-bit fields because MAD layouts are only guaranteed natural alignment up to 32 bits.
- Integration role: this is the low-level extraction/packing substrate used by spec-driven headers such as `ibta_vol1_c12.h`. It turns table offsets/masks into typed accessor macros without per-field handwritten code.
- Risks: `_IBA_SET_MEM` has an explicit FIXME that trailing bytes are not cleared, so partial writes can leave stale data. Callers must also provide correct field descriptors; wrong offsets silently corrupt wire data.
- Study notes: treat the macro expansion order as the key design. The “field tuple” pattern is what makes later chapter-specific headers concise.
