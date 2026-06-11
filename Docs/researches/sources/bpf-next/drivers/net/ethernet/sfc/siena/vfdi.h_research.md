# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/vfdi.h

Source group: `group-002648-e15d61ea3732`
Grouped report: `Docs/researches/groups/group-002648-e15d61ea3732_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/vfdi.h`
Defines the Virtual Function Driver Interface protocol between a VF driver and the Siena PF driver. It specifies user-event framing (`VFDI_EV_*` bitfields), request opcodes and response codes, the request structure `struct vfdi_req`, and the asynchronously DMA’d status structure `struct vfdi_status`. This header is effectively an ABI surface for PF/VF interoperation, including sequencing, page alignment, peer lists, and generation counters. Risk is high for compatibility: layout or semantic changes here would directly break PF/VF communication.
