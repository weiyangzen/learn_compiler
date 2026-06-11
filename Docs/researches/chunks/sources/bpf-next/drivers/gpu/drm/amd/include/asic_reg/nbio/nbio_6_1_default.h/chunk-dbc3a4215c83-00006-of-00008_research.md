## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`

This chunk is a generated-style AMDGPU ASIC register default header for NBIO 6.1, specifically a dense run of `#define` constants named `smnDWC_E12MP_PHY_X4_NS_X4_2_*_DEFAULT`. It contains no functions or types, only compile-time default values for SMN/DWC PCIe/PHY-related registers.

Important symbol families visible:

- `LANE3_*`, `LANEX_*`, and `RAWLANE{0..3}_*`: per-lane PHY defaults for PCS/PMA transfer signals, FSM status/control, AON adaptation/offset registers, IRQ control, TX/RX control, CDR/VCO calibration, RX adaptation, statistics, and analog TX/RX defaults.
- `RAWCMN_DIG_MEM_CMN{2..6}_B*_R*_DEFAULT` and `RAWCMNX_DIG_MEM_CMN*`: large indexed blocks of common PHY microcode/config memory defaults. The repeated `B0..B7` and `R0..R31` naming suggests bank/register slots rather than semantically named fields.
- `SUPX_DIG_*` / `SUPX_ANA_*`: supervisor/common PLL and reference-clock defaults, including MPLLA/MPLLB override inputs, SSC settings, power-control timing thresholds, RTUNE values, and analog PLL miscellaneous defaults.
- Many defaults are zero, but nonzero values such as `0x00000043`, `0x00005000`, `0x00000d00`, `0x00005200`, `0x0000894a`, `0x000000de`, `0x00007d09`, `0x000003ff`, and repeated `0x00000080`/`0x00000800` are likely hardware-reset or firmware-programming constants.

Dependencies and integration role:

- This header is meant to be included by AMDGPU/NBIO register programming code or generated register tables that need symbolic reset/default values.
- The `smn` prefix indicates System Management Network register naming; consumers likely pair these `_DEFAULT` constants with address and mask headers from the same ASIC register tree.
- Because this is a header of preprocessor constants, there is no runtime dependency in this chunk beyond C preprocessing and whatever driver code includes it.

Risks and maintenance notes:

- Values are hardware-contract data. A one-bit change can affect PCIe PHY bring-up, PLL behavior, lane training, power states, IRQ behavior, calibration, or link stability.
- The chunk is partial: it starts mid-file after a bare `0x00000008` and ends at a truncated `#defi`, so include guards, generation metadata, surrounding register families, and complete final definitions are not visible.
- Repeated lane blocks for `RAWLANE0` through `RAWLANE3` appear intentionally identical in this visible region. Manual edits risk inconsistent lane defaults.
- `RAWCMN` and `RAWCMNX` blocks visibly duplicate long sequences; these may represent concrete and wildcard/common variants. Treat differences, if any, as significant rather than cleanup opportunities.
- The file is ABI/binary-tooling relevant in the sense that constants drive low-level hardware programming, but this chunk exposes no binary format, struct layout, syscall ABI, or executable logic.

Study notes:

- Read names hierarchically: `smn` + DWC PHY instance + lane/common/supervisor region + register group + `_DEFAULT`.
- For debugging, compare consumers against corresponding address/mask headers, not just this default header; these values only say what to write or expect, not where fields live.
- The highest-signal areas in this chunk are PLL/supervisor defaults, lane TX/RX power and calibration controls, IRQ masks/clears, and RX adaptation/CDR defaults.
