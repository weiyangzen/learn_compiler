## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`

This chunk is the beginning of an AMDGPU DRM ASIC register-offset header for DPCS 4.2.0. It contains only preprocessor constants: no functions, types, inline helpers, or executable logic. Its purpose is to provide symbolic names for memory-mapped display/PHY register offsets and indirect CR register indices used by AMD display driver code.

Important symbols are grouped by hardware address block comments. The file starts with include guard `_dpcs_4_2_0_OFFSET_HEADER`, then defines direct MMIO-style `reg*` offsets plus paired `*_BASE_IDX` constants, almost always set to `2`. Visible direct-register groups include:

- `DPCSSYS_CR0` through `DPCSSYS_CR4` address/data registers.
- `PWRSEQ0` and `PWRSEQ1` panel power sequencing, GPIO, backlight PWM, delays, reference dividers, and spare registers.
- `RDPCSTX0` through `RDPCSTX4` DisplayPort PCS TX control, clock, interrupt, PHY control, fuse, debug, scratch, SRAM, PLL update, and override registers.
- `DCIO` common display I/O registers for ref clocks, UNIPHY link/channel controls, pinstraps, intercept state, GPIO pad controls, HPD/DDC/AUX, power sequence enables, and soft reset.
- `DCIO_UNIPHY1` through `DCIO_UNIPHY4` reserved macro control ranges.

The second major visible region defines indirect CR indices using `ixDPCSSYS_CR0_*`. These cover CR0 supervisor digital/analog PLL and bandgap controls, lane-specific TX/RX power/calibration/status blocks, raw common registers, raw lane PCS/FSM/IRQ/PMA/TX/RX control blocks, and the start of raw always-on lane registers. Address patterns are highly regular: lane blocks use offsets like `0x1000`, `0x1100`, `0x1200`, `0x1300`, and raw lanes use `0x3000`, `0x3100`, `0x3200`, `0x3300`.

Dependencies are implicit: consumers must include this header alongside matching mask/shift headers and AMDGPU register access helpers. This file by itself supplies numeric addresses only; bitfield meanings are not visible here.

Integration role is hardware binding. Driver code can use these constants to access exact ASIC registers without hard-coded literals. The `reg*` names likely feed MMIO register access paths, while `ix*` names identify indirect CR-space addresses reached through CR address/data registers such as `regDPCSSYS_CR0_DPCSSYS_CR_ADDR` and `regDPCSSYS_CR0_DPCSSYS_CR_DATA`.

Risks are mostly correctness and maintainability risks from generated hardware tables. A wrong offset, duplicated alias, or mismatched `BASE_IDX` could cause writes to the wrong display PHY, power sequencing, or GPIO register. Several visible numeric ranges intentionally overlap across differently named blocks, for example `RDPCSTX1_*` and `DCIO_UNIPHY1_*` both occupy `0x2a08`-style addresses, so users must understand the address block context. The chunk ends mid-definition at `ixDPCSSYS_CR0_RAWAONLANE0_DIG_RX_PHSADJ_LIN`, so this is not a complete view of the header.

Study notes: treat this as ABI-like hardware interface data, not normal hand-authored logic. Preserve exact names and values when editing. Compare changes against vendor register specs or generated sources, and check companion mask/shift headers before interpreting any field. The regular lane/address patterns are useful for orientation but should not be used to invent missing constants.
