## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`

**Purpose**  
Partial view of a generated register-offset header for AMD DCN 3.0.1 display hardware. It defines `#define` macros mapping symbolic MMIO register names to word offsets plus a companion `*_BASE_IDX` selector. There is no executable logic here; the file is a hardware address map.

**Important symbols / configuration structure**  
Macros are organized by `addressBlock` comments, which are the main structure to study.

Key visible block families:
- `dce_dc_mmhubbub_vga_dispdec`: legacy VGA decode/render registers such as `mmVGA_RENDER_CONTROL`, `mmVGA_MEMORY_BASE_ADDRESS`, `mmD1VGA_CONTROL` through `mmD6VGA_CONTROL`.
- `dce_dc_dccg_*`: display clock generation registers such as `mmDP_DTO*`, `mmOTG*_PIXEL_RATE_CNTL`, `mmDPPCLK*_DTO_PARAM`, `mmDISPCLK_FREQ_CHANGE_CNTL`, `mmDENTIST_DISPCLK_CNTL`.
- `dce_dc_dmu_*` / `dmcub` / `dmcu`: microcontroller, power-gating, interrupt, mailbox, timer, and firmware-memory windows, e.g. `mmDMCU_CTRL`, `mmDMCUB_REGION*`, `mmDMCUB_INBOX*`, `mmDMCUB_OUTBOX*`, `mmDOMAIN*_PG_*`.
- `dce_dc_hda_*` / Azalia: HDA controller, streams, endpoints, DTO, CRC, codec root/endpoint/input-endpoint registers such as `mmAZALIA_AUDIO_DTO`, `mmAZF0STREAM*`, `mmAZF0ENDPOINT*`.
- `dce_dc_mmhubbub_*` and `dce_dc_dchubbub_*`: writeback/MM hub and display hubbub memory arbitration, warmup, VM, watermark, CRC, timeout, and retention-path registers, e.g. `mmMMHUBBUB_WARMUP_*`, `mmDCHUBBUB_ARB_*`, `mmDCN_VM_CONTEXT*`.
- Per-pipe replicated display blocks: `HUBP0/1/2_*`, `HUBPREQ0/1_*`, `HUBPRET0/1_*`, `CURSOR0_0/0_1_*`. These show the repeated pipeline layout for multiple display planes.

Notable patterns:
- Many names share the same numeric offset but have different aliases, e.g. `mmCORB_CONTROL`, `mmCORB_STATUS`, `mmCORB_SIZE` all at `0x0001`; interpretation depends on access semantics/bitfields.
- `*_BASE_IDX` varies (`0`, `1`, `2`), so consumers must combine offset plus correct base table/instance.
- Register families are heavily replicated by instance number rather than abstracted in C.

**Dependencies**  
This header depends only on the C preprocessor. Its practical consumers are MMIO programming code that already knows:
- which base address table corresponds to each `BASE_IDX`,
- which IP block instance is being targeted,
- which bitfield/mask definitions apply to each register name.

This file alone is insufficient to program hardware safely because it provides offsets only, not field encodings or access ordering.

**Integration role**  
This is low-level ABI-like data for the AMD DRM display stack. Driver code uses these macros to issue reads/writes into DCN blocks for:
- display clock setup,
- plane/surface programming,
- VM aperture configuration,
- hub arbitration and watermark tuning,
- audio transport setup,
- microcontroller mailbox/firmware coordination,
- cursor/writeback/interrupt control.

Because these constants encode the hardware contract, they are foundational for any display bring-up or ASIC-specific path.

**Risks / maintenance concerns**  
- Alias collisions are easy to misuse: identical offsets with different symbolic names rely on surrounding access context.
- `BASE_IDX` mistakes can silently target the wrong register space.
- Replicated per-pipe definitions (`HUBP0`, `HUBP1`, `HUBP2`, etc.) invite copy/paste bugs in consuming code.
- This chunk is truncated mid-`HUBP2` section, so it is not a complete view of the file.
- As generated hardware-description data, edits should be treated cautiously; manual divergence from matching mask/shift headers would be dangerous.

**Study notes**  
Start by reading this file as a block map, not as individual registers. The most useful study grouping from this chunk is:
1. clocking (`DCCG`),
2. memory/arb/VM (`MMHUBBUB`, `DCHUBBUB`, `DCN_VM_CONTEXT*`),
3. plane programming (`HUBP*`, `HUBPREQ*`, `HUBPRET*`, `CURSOR*`),
4. firmware/control processors (`DMCU`, `DMCUB`, `DMU`),
5. audio (`AZALIA`, `AZF0STREAM*`, codec endpoint/root blocks).

For reverse-mapping driver behavior, the replicated pipe blocks and the VM/arbitration sections are likely the highest-value areas in this chunk.
