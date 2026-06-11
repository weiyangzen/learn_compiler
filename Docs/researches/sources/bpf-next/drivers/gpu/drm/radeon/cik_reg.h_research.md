# Research: sources/bpf-next/drivers/gpu/drm/radeon/cik_reg.h

Source group: `group-001775-db5efca7d102`
Grouped report: `Docs/researches/groups/group-001775-db5efca7d102_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/cik_reg.h`
- Register-definition header for a narrower subset of CIK hardware blocks, focused on display surfaces/cursors, SDMA queue/watchpoint support, and selected debug/control registers.
- Important definitions include framebuffer format programming (`CIK_GRPH_*`), cursor control/addressing (`CIK_CUR_*`), SDMA RLC ring registers (`SDMA0_RLC0_*`), address-watch enums, and `union TCP_WATCH_CNTL_BITS` for watchpoint control bitfield access.
- Dependencies include fixed-width integer types for the union and whatever generic MMIO helpers consume these offsets/macros; this file supplies constants, not accessors.
- Integration role is to centralize low-level ABI between driver code and the hardware register map, especially for display programming and SDMA/debug tooling.
- Risk: bitfield union layout is compiler- and endianness-sensitive in principle, so the `TCP_WATCH_CNTL_BITS` view is more fragile than plain mask/shift macros; the rest of the file also embeds many magic numeric encodings.
- Study note: this header overlaps conceptually with `cikd.h` but is much smaller and more specialized; track which source files include which header to infer ownership boundaries.
