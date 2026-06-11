## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`

This chunk is a partial hardware register-offset header for AMD DCN 4.1.0 display blocks. It contains only preprocessor `#define`s mapping symbolic register names to numeric offsets plus companion `*_BASE_IDX` macros. There is no executable code in this view.

Purpose:
- Provides register address constants for display-engine programming in the AMD DRM driver.
- Organizes offsets by `addressBlock` comments, with visible blocks for DP/DIG, HDMI/TMDS, AFMT audio, VPG/DME packets, DC I2C, DIO/DCIO, GPIO, UNIPHY, power sequencing, DSC, DCOH AUX/HPD/PHY mux, and the beginning of HPO.
- Most visible registers use `*_BASE_IDX 2`; the visible HPO registers use `*_BASE_IDX 3`.

Important symbols/configuration:
- DisplayPort stream/link blocks: `regDP2_*`, `regDP3_*` cover link control, pixel format, MSA timing, DPHY training/CRC/scrambling, secondary packets, MSE/MSO, ALPM, symbol counters, and panel replay control.
- DIG encoder blocks: `regDIG2_*`, `regDIG3_*` include front-end/back-end enable/clock controls, HDMI packet controls, ACR/audio registers, HDCP I2C controls, TMDS controls, and version registers.
- AFMT/VPG/DME blocks: `regAFMT0_*` through `regAFMT3_*`, `regVPG0_*` through `regVPG3_*`, and `regDME0_*` through `regDME3_*` provide audio formatter, generic packet, and metadata-engine registers.
- I2C/GPIO/HPD/AUX: `regDC_I2C_*`, `regDC_GPIO_*`, `regDP_AUX0_*` through `regDP_AUX3_*`, and `regHPD0_*` through `regHPD3_*` cover DDC/I2C transactions, GPIO pads, AUX channel control/status, and hotplug interrupt/control registers.
- DSC blocks: `regDSC_TOP0_*` through `regDSC_TOP3_*`, `regDSCCIF*`, and `regDSCC*` define DSC top, interface, PPS config, status, interrupt, power, error, fullness, and debug registers.
- UNIPHY blocks expose many `regDCIO_UNIPHY{0..3}_UNIPHY_MACRO_CNTL_RESERVED{0..57}` offsets, indicating reserved PHY macro control address space is still named for register-table use.

Dependencies:
- This chunk has no includes or type dependencies visible.
- Consumers depend on exact macro names and values, typically through AMD display register tables and register access helpers elsewhere.
- The file likely pairs with separate mask/shift headers, but that is not visible in the chunk.

Integration role:
- Acts as an ABI-like contract between driver code and DCN 4.1.0 hardware register layout.
- Enables code to address repeated hardware instances by symbolic block/register names while preserving per-block base index information.
- The repeated DP/DIG/AFMT/VPG/DME/DSC patterns suggest instance-specific register tables are assembled from these macros elsewhere.

Risks:
- Any incorrect offset or `BASE_IDX` can cause reads/writes to the wrong hardware register, affecting display bring-up, link training, audio packets, AUX/DDC, HPD handling, DSC, power sequencing, or PHY control.
- The chunk starts mid-file and ends mid-HPO block, so include guards, generation metadata, earlier DP2 definitions, later HPO registers, and consistency with neighboring files are not visible.
- Many registers are sequential, but there are intentional gaps; automated edits must preserve gaps rather than renumbering.
- Reserved UNIPHY symbols should not be treated as semantically understood registers without matching documentation or mask definitions.

Study notes:
- Read this as data, not logic: the meaningful structure is naming convention plus address-block grouping.
- For debugging, match a register by instance prefix first (`DP3`, `DIG2`, `AFMT1`, `DSCC0`, etc.), then by functional suffix.
- `*_BASE_IDX` is as important as the offset; visible DCN/DIO/DCIO/DSC blocks mostly use base index `2`, while HPO begins with base index `3`.
- Do not derive register behavior from names alone; bit meanings are not present in this offset header.
