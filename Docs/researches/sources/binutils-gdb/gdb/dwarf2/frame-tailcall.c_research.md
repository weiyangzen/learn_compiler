# Research: sources/binutils-gdb/gdb/dwarf2/frame-tailcall.c

Source group: `group-000297-b183c41e273d`
Grouped report: `Docs/researches/groups/group-000297-b183c41e273d_research.md`

## `sources/binutils-gdb/gdb/dwarf2/frame-tailcall.c`
Purpose: implements virtual tail-call frame unwinding layered on top of DWARF call-site info, so optimized tail calls can appear as logical frames. Important symbols: `tailcall_cache`, cache hash/equality and refcount helpers, `dwarf2_tailcall_sniffer_first`, `dwarf2_tailcall_prev_register_first`, `tailcall_frame_sniffer`, `tailcall_frame_this_id`, `pretend_pc`, and exported unwinder `dwarf2_tailcall_frame_unwind`. Dependencies: frame unwinder interfaces, call-site chains from DWARF location/call-site logic, register/frame APIs, hashtab. Integration role: supplements normal DWARF frame unwinding by fabricating intermediate frames and adjusting PC/SP semantics across tail-call chains. Risks: correctness depends on unambiguous `call_site_find_chain` results; cache lifetime is shared across fabricated frames and managed manually; SP recovery is conditional and architecture-sensitive. Study notes: the chain model distinguishes “bottom” real callee frame from preceding virtual frames, and uses `artificial_depth` in frame IDs to keep them unique/stable.
