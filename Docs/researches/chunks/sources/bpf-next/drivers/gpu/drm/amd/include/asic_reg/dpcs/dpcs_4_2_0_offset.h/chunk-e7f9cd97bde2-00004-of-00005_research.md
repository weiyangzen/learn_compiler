## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`

This chunk is a generated-style AMDGPU ASIC register offset header. It contains only C preprocessor `#define` constants mapping symbolic DPCS/DPCSSYS register names to hexadecimal indirect-register offsets. The visible slice is not a standalone compilable view: it begins after a partially cut macro value (`0x804c`) and ends mid-symbol at `ixDPCSSYS_CR3_LANEX_DIG_ANA_TX_`.

Important visible symbol families:

- `ixDPCSSYS_CR2_*`: tail of the CR2 register map, including `SUPX`, `LANEX`, `RAWMEM`, and `RAWLANEX` regions.
- `ixDPCSSYS_CR3_*`: start and large middle of the CR3 register map under the visible address block comment `dpcssys_cr3_rdpcstxcrind`, base address `0x0`.
- CR3 region layout visible in offsets:
  - `SUP_*` at `0x0000` range for supervisor/common digital and analog MPLL/RTUNE/BG controls.
  - `LANE0..LANE3_*` around `0x1000`, `0x1100`, `0x1200`, `0x1300`.
  - `RAWCMN_*` around `0x2000`.
  - `RAWLANE0..RAWLANE3_*` around `0x3000`, `0x3100`, `0x3200`, `0x3300`.
  - `RAWAONLANE0..RAWAONLANE3_*` around `0x4000`, `0x4100`, `0x4200`, `0x4300`.
  - Generic/indexed forms `RAWAONLANEX_*`, `SUPX_*`, and `LANEX_*` around `0x7000`, `0x8000`, and `0x9000`.

The constants cover hardware blocks for MPLL A/B control, spread-spectrum clocking, reference clock and power-up timing, RTUNE calibration/status, lane TX/RX power states, VCO calibration, CDR/DPLL, RX adaptation and DFE status, analog TX/RX override/status, PCS/PMA transfer interfaces, FSM monitors, IRQ status/clear/mask registers, SRAM/ROM windows, and firmware/config/status fields.

There are no functions, types, bit masks, includes, or runtime logic in this chunk. Integration is by inclusion from AMDGPU display/link code or generated register-access helpers that need stable symbolic names for hardware offsets. The dependency direction is outward: code depends on these macros, while this header itself depends only on the C preprocessor.

Risks and study notes:

- These values are hardware ABI: changing names or offsets can silently break register programming.
- Numeric gaps are present and likely meaningful; consumers must not assume dense contiguous ranges.
- Similar lane blocks repeat with fixed offset strides, but lane-specific omissions exist in the visible text, so avoid deriving all registers mechanically from one lane without checking the table.
- This file provides offsets only, not field definitions; bit-level interpretation must come from matching mask/shift headers or hardware docs outside this chunk.
- The `LANEX`, `SUPX`, and `RAW*X` forms appear to be generic/indexed aliases for repeated blocks, useful when driver code computes per-lane/per-instance access.
