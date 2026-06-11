# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_fdi_regs.h

Source group: `group-001661-27d773084ea1`
Grouped report: `Docs/researches/groups/group-001661-27d773084ea1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_fdi_regs.h`
FDI register definitions for PLL BIOS settings, TX/RX control, link training patterns, misc timing knobs, TU size, and RX interrupt bits. Important configuration points: different training encodings for ILK/SNB/IVB/CPT, `FDI_DP_PORT_WIDTH()`, `FDI_RX_MISC`, and IIR/IMR lock bits. Risk/study note: many macros are raw shifts rather than `REG_FIELD_PREP()`, reflecting older register style and making misuse easier in new code.
