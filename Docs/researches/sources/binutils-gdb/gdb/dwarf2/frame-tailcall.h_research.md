# Research: sources/binutils-gdb/gdb/dwarf2/frame-tailcall.h

Source group: `group-000297-b183c41e273d`
Grouped report: `Docs/researches/groups/group-000297-b183c41e273d_research.md`

## `sources/binutils-gdb/gdb/dwarf2/frame-tailcall.h`
Purpose: declares the tail-call unwinder entry points. Important symbols: `dwarf2_tailcall_sniffer_first`, `dwarf2_tailcall_prev_register_first`, and `dwarf2_tailcall_frame_unwind`. Dependencies: frame/value forward declarations. Integration role: consumed by `frame.c` to attach tail-call support to ordinary DWARF frame caches and by the frame unwinder registry. Risks: API exposes raw `void **tailcall_cachep`, so callers must follow the expected ownership and initialization protocol. Study notes: this is intentionally narrow; almost all behavior lives in `frame-tailcall.c`.
