## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`

This chunk is a generated MMIO register-offset map for AMD DCN 3.0.2 display hardware. It contains only `#define` constants: symbolic register names like `mmDCCG_GTC_CNTL` and companion `*_BASE_IDX` selectors. The `addressBlock` comments partition the file by hardware IP block, so this header acts as the address dictionary that other DCN register-access code uses when programming clocks, display pipes, hubbub, DMU/DMCU/DMCUB firmware interfaces, HDA/Azalia audio, and VM/page-table state.

Important visible symbol groups:
- Legacy/VGA block: `mmVGA_*`, `mmCRTC8_*`, `mmSEQ8_*`, `mmDAC_*`, `mmATTR*`, `mmGRPH8_*`. Several aliases intentionally share the same numeric offset, which matches indexed VGA register behavior.
- DCCG/clocking: `mmPHYPLL*`, `mmDP_DTO*`, `mmDSCCLK*`, `mmDPPCLK*`, `mmOTG*_PIXEL_RATE_CNTL`, `mmDENTIST_DISPCLK_CNTL`, `mmDCCG_*`. These are central for display/audio DTOs, pixel clock routing, gating, resets, and timing counters.
- Perfmon instances: repeated `mmDC_PERFMON{0..7}_*` sets show a templated per-block performance-counter interface.
- Power/firmware/control microcontrollers: `mmDOMAIN*_PG_*`, `mmDMCU_*`, `mmDMCUB_*`, `mmDMU_*`, interrupt destination/status registers. The DMCUB region/inbox/outbox/timer/scratch registers are especially ABI-sensitive because they back host-to-firmware communication.
- Memory/writeback/hubbub: `mmMCIF_WB_*`, `mmMMHUBBUB_*`, `mmDCHUBBUB_*`, `mmDCN_VM_*`. These cover buffering, warmup, watermarking, arbitration, timeout detection, framebuffer location, and per-context VM page-table programming.
- Display pipes: repeated `mmHUBP*`, `mmHUBPREQ*`, `mmHUBPRET*`, `mmCURSOR*` families expose per-pipe surface addresses, tiling, viewport, TTU/prefetch, flip/in-use tracking, cursor buffers, and memory power control.
- Audio/HDA: `mmAZ*`, `mmAZALIA_*`, `mmAZF0STREAM*`, `mmAZF0ENDPOINT*`, `mmAZF0INPUTENDPOINT*` register sets map the display-audio codec/controller interface.

Dependencies and integration role:
- This header depends on companion field-definition headers and the driver’s MMIO access helpers; by itself it provides offsets only, not bit layouts or read/write logic.
- The numeric values and `BASE_IDX` values are part of the hardware programming contract. Driver source for DCN 3.0.2 will include this header to convert symbolic register names into actual register addresses within the correct register aperture/index space.
- The repeated per-instance naming pattern suggests higher-level code can share logic across OTGs, HUBPs, VM contexts, perfmons, and audio streams by substituting the appropriate symbol set.

Risks:
- Alias collisions are intentional in some legacy blocks, so naive tooling that assumes one offset maps to one semantic register will misread the hardware model.
- Using the wrong `*_BASE_IDX` with a correct offset can still target the wrong block/aperture.
- Because this is generated data, manual edits would be fragile and likely lost on regeneration.
- This chunk ends partway through the `HUBP2` area, so any full-pipe replication beyond what is shown should not be assumed from this prompt alone.

Study notes:
- Read this file as a hardware inventory, not executable logic.
- The most important structural cue is the `addressBlock` comment: it tells you which IP block owns each register family.
- Repetition reveals architecture: pipe-local blocks (`HUBP0/1/2`, `HUBPREQ0/1`, cursors), system blocks (`DCCG`, `DCHUBBUB`, `MMHUBBUB`), and firmware/interrupt blocks (`DMCU`, `DMCUB`, `DMU`).
- For practical reverse-mapping, pair these offsets with the corresponding bitfield header and the DCN 3.0.2 driver code that performs the actual register programming.
