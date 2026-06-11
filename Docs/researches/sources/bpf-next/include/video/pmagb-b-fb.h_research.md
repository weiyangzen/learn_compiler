# Research: sources/bpf-next/include/video/pmagb-b-fb.h

Source group: `group-003889-eafdebc02d92`
Grouped report: `Docs/researches/groups/group-003889-eafdebc02d92_research.md`

## `sources/bpf-next/include/video/pmagb-b-fb.h`
Purpose: resource and timing-register definitions for the DEC TURBOchannel PMAGB-B smart framebuffer card. Important symbols are the card resource offsets, SFB register offsets, shift/mask constants for horizontal and vertical timing fields and video base, and the Bt459 byte-wide register offsets. Integration is board-specific setup for SFB timing programming and DAC access; risks are raw mask/shift packing requirements and no helper macros to prevent field-mix mistakes. Study note: `SFB_REG_TCCLK_COUNT` and `SFB_REG_VIDCLK_COUNT` suggest mode derivation paths worth tracing in the driver.
