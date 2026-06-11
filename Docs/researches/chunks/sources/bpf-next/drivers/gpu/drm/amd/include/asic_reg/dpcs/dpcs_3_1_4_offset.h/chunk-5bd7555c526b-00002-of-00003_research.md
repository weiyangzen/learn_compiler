## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`

This chunk is a generated-style AMD GPU register offset header for the DPCS 3.1.4 block. It consists entirely of `#define` constants mapping symbolic register names to hexadecimal indirect-register offsets. The visible range covers the tail of `DPCSSYS_CR1` lane/common/register groups and the beginning of `DPCSSYS_CR2`.

Important symbol patterns:

- `ixDPCSSYS_CR1_LANE{1,2,3}_...`: per-lane CR1 register offsets for ASIC override paths, TX/RX power control, RX adaptation, RX statistics, analog TX/RX controls, and test/measurement registers.
- `ixDPCSSYS_CR1_RAWCMN_...`: CR1 raw common block registers for MPLL state/control, SRAM init, firmware/PCS ID, always-on tuning values, and common power/reference controls.
- `ixDPCSSYS_CR1_RAWLANE{0..3}_...`: raw per-lane PCS/PMA/FSM/IRQ/TX/RX control offsets. The pattern repeats by lane with `0x100` spacing, e.g. `RAWLANE0` at `0x3000`, `RAWLANE1` at `0x3100`, etc.
- `ixDPCSSYS_CR1_RAWAONLANE{0..3}_...`: always-on lane calibration/adaptation/status registers, also repeated by lane with `0x100` spacing.
- `ixDPCSSYS_CR1_*LANEX*` and `RAW*LANEX*`: generic lane-X aliases at high offset windows such as `0x9000`, `0x7000`, and `0xe000`.
- `ixDPCSSYS_CR1_SUPX_...`: supervisor/common high-window aliases around `0x8000`.
- `ixDPCSSYS_CR2_...`: a new address block begins with the comment `// addressBlock: dpcssys_cr2_rdpcstxcrind`, base address `0x0`, then repeats the same supervisor and lane register layout for CR2.

Dependencies are preprocessor-level only: consumers include this header to use stable register names with AMDGPU register access helpers elsewhere. This file does not define bit fields, masks, functions, structs, or runtime logic; it only supplies numeric offsets.

Integration role: the constants are ABI/hardware-contract data for the AMD DRM driver. Correct values are critical because any register read/write using these names targets hardware directly through an indirect register aperture. The repeated lane and block naming lets higher-level driver code select CR instance, lane, and functional sub-block without hard-coding raw offsets.

Risks:

- Offset typos are high impact: a single wrong value can write the wrong PHY/PLL/adaptation/control register.
- The chunk shows partial-file boundaries: it starts mid-definition context and ends truncated at `#define ixDPCSSYS_CR2`, so include guards, generator comments, earlier CR1 offsets, and later CR2 entries are not visible here.
- Similar repeated names across `CR1`, `CR2`, `LANE`, `RAWLANE`, `RAWAONLANE`, `LANEX`, and `SUPX` make copy/paste mistakes easy to miss in review.
- Some lanes expose fewer visible RX/analog symbols than others in this chunk, but the surrounding file is unavailable, so absence should not be treated as a hardware fact from this view alone.

Study notes: read these names hierarchically: `ix` prefix, DPCS system instance (`CR1`/`CR2`), block (`SUP`, `LANE2`, `RAWLANE0`, `RAWAONLANE3`, etc.), then subsystem (`DIG_ASIC`, `DIG_RX_ADPTCTL`, `DIG_IRQ_CTL`, `ANA_TX`, `MPLL`, `RTUNE`). The numeric layout is structured: per-lane windows commonly advance by `0x100`, with functional clusters inside each window.
