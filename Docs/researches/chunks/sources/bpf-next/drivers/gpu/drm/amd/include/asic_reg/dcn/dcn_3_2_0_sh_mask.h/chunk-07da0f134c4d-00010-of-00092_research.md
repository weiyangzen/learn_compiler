## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

**Purpose:** Partial AMD DCN 3.2.0 generated register bitfield header. This chunk defines C preprocessor `#define` constants for hardware register field shifts and masks, used to compose/extract MMIO register values.

**Important symbols/configuration:** Visible macros follow `BLOCK_REGISTER__FIELD__SHIFT` and `..._MASK`. Covered address blocks include ABM2/ABM3 backlight and histogram/luma controls, DPG0-3 display pattern generator fields, FMT0-3 formatter clamp/dither/pixel-encoding fields, OPPBUF/OPP_PIPE/OPP_PIPE_CRC0-3 output-pipe fields, DSCRM0-3 DSC forwarding fields, OPP top clock/ABM selection fields, ODM0-3 OPTC input segmentation/DSC fields, and a large OTG0 timing/interrupt/CRC/global-sync section. The chunk ends mid-OTG1 definitions.

**Dependencies:** No functions or types are visible. The file depends only on C preprocessing, but these constants are meant to pair with register address definitions and AMD display register-access helpers elsewhere. The `L` suffix indicates integer constants intended for bit operations in C.

**Integration role:** This header is part of the AMD DRM display hardware ABI layer. Driver code can use these masks/shifts to program display timing, dithering, CRC capture, output segmentation, DSC forwarding, adaptive backlight, update locks, interrupts, and status polling for DCN 3.2.0 hardware.

**Risks:** The chunk starts in the middle of a macro sequence (`x18`), so surrounding context such as include guards and preceding fields is unavailable. Constants like `0x80000000L` require care in signed/width-sensitive expressions. Repeated per-instance blocks are easy to confuse (`FMT0` vs `FMT1`, `OTG0` vs `OTG1`). Lock, pending, clear, interrupt, and status fields likely have ordering or write semantics, but this header only gives bit positions, not safe programming sequences.

**Study notes:** Treat this as generated hardware contract data, not logic. Study by grouping macros by address block, then by repeated instance number. For field access, combine `MASK` and `SHIFT` rather than hard-coding numeric values. The OTG0 section is especially important for display timing, vertical interrupts, CRC windows/results, DRR timing, global sync, and master update locks.
