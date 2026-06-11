# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_12_0_0_offset.h

Source group: `group-001549-3efc62ff02fb`
Grouped report: `Docs/researches/groups/group-001549-3efc62ff02fb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_12_0_0_offset.h`
- Purpose: small SMUIO 12.0.0 offset header for two GFX/power-status registers.
- Important symbols/configuration: `mmSMUIO_GFX_MISC_CNTL` at `0x00c8` with `BASE_IDX 0`, and `mmPWR_MISC_CNTL_STATUS` at `0x0183` with `BASE_IDX 1`.
- Dependencies: requires a matching mask header for field decoding; the split base indices imply two different register apertures or blocks.
- Integration role: exposes just enough addressing to query or control GFXOFF/power-state related status, not the full SMUIO block.
- Risks: the mixed `BASE_IDX` values are easy to mishandle. A caller that treats both registers as belonging to the same block would read the wrong hardware location.
- Study notes: this header is much more focused than the 11.x/13.x SMUIO maps; it is effectively a narrow status/control slice.
