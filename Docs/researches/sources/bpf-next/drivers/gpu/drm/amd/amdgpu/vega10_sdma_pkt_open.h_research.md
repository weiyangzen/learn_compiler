# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vega10_sdma_pkt_open.h

Source group: `group-001366-0c97df607f7a`
Grouped report: `Docs/researches/groups/group-001366-0c97df607f7a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vega10_sdma_pkt_open.h`
Purpose: hardware packet definition header for Vega10 SDMA command streams. It encodes the SDMA ABI as preprocessor constants and bitfield-pack macros used to build command packets word-by-word.

Important symbols/configuration: top-level opcodes (`SDMA_OP_*`) and subopcodes (`SDMA_SUBOP_*`) define the packet families, then each packet layout is described by macros of the form `..._<field>_{offset,mask,shift}` plus a packer macro `...(x)`. Coverage is broad: linear/tiled copies, dirty-page/physical/broadcast variants, PTE/PDE ops, write/fill/poll/atomic/timestamp/trap/fence/indirect packets, plus AQL packet formats (`SDMA_AQL_PKT_*`). Word offsets document the on-wire DW layout, which is the main thing to study.

Dependencies/integration role: this file has no C logic; it is a shared low-level contract for SDMA ring emitters elsewhere in amdgpu. It sits directly at the hardware interface, so its naming and bit positions are effectively part of the GPU packet ABI.

Risks: everything is macro-based, so there is no type checking, range validation, or collision prevention between fields. A wrong mask/shift or an out-of-range caller value silently emits a bad packet. The volume and repetition also make copy/paste defects hard to spot. Study by following one packet end-to-end, e.g. `SDMA_PKT_COPY_LINEAR_*`, then use the naming pattern to decode the rest.
