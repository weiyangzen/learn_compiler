# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_ddp.h

Source group: `group-002496-60876cb91553`
Grouped report: `Docs/researches/groups/group-002496-60876cb91553_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_ddp.h`
Purpose: declares DDP package formats, state/result enums, package/segment/section structs, section IDs, field-vector/label/TCAM layouts, enumeration state, and a few exported helpers.

- Important symbols/config: supported package version (`ICE_PKG_SUPP_VER_*`) vs package file format version (`ICE_PKG_FMT_VER_*`); `enum ice_ddp_state`; on-disk/in-memory layout structs like `ice_pkg_hdr`, `ice_generic_seg_hdr`, `ice_seg`, `ice_buf_hdr`, `ice_sign_seg`, `ice_meta_sect`; section IDs for switch/parser/runtime content; max profile/FV constants; package builder helpers (`struct ice_buf_build`, `ice_pkg_buf_*` APIs).
- Dependencies: `ice_type.h` and generic kernel list/bitmap facilities via included types/macros.
- Integration role: ABI-like schema for package parsing/building in `ice_ddp.c`; any mismatch here would corrupt DDP download/update logic.
- Risks/study notes: many structs are effectively wire/storage formats and must remain layout-stable; section IDs and bounds (`ICE_MIN/MAX_*`) are central to safety checks; segment/signing constants encode device-family policy.
