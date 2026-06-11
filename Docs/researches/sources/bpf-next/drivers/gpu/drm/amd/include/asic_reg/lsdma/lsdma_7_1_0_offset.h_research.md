# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/lsdma/lsdma_7_1_0_offset.h

Source group: `group-001487-47fae033f461`
Grouped report: `Docs/researches/groups/group-001487-47fae033f461_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/lsdma/lsdma_7_1_0_offset.h`
Purpose: minimal register address map for the LSDMA 7.1.0 PIO programming subset.

Important symbols/configuration: it defines offsets for `regLSDMA_PIO_SRC_ADDR_LO/HI`, `regLSDMA_PIO_DST_ADDR_LO/HI`, `regLSDMA_PIO_COMMAND`, `regLSDMA_PIO_CONSTFILL_DATA`, `regLSDMA_PIO_CONTROL`, and `regLSDMA_PIO_STATUS`. Every register also has `*_BASE_IDX` set to `0`, indicating a single base block in this view.

Dependencies: meant to be paired with the 7.1.0 shift/mask header for field encoding/decoding. Driver code still needs surrounding MMIO infrastructure and any register base address definitions not shown here.

Integration role: this is the addressing half of the LSDMA 7.1.0 PIO ABI. It lets code reach the right MMIO slots, while the companion mask header defines the bit layout inside each slot.

Risks: the file is intentionally sparse; it only covers PIO registers, so code must not assume it is a full LSDMA 7.1.0 map. Because the offsets are versioned, mixing them with 7.0.0 field macros or control flow would silently misprogram hardware.

Study notes: treat this as a thin companion table, not as logic. The key research question is how callers combine these offsets with `lsdma_7_1_0_sh_mask.h` to issue PIO copies or constant fills.
