# Chunk Research: chunk_069c33731a34_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`
Line range: 11466-14274

## Scope

This chunk is a generated-style AMDGPU NBIO 6.1 register-default header segment. It contains 2,800 C preprocessor `#define` constants ending in `_DEFAULT`; each macro gives the reset/default value for a hardware register in NBIO/LCU PIPE PCS, KPFIFO, KPNP, and DWC E12MP PHY X4 namespaces.

There are no functions, types, inline helpers, runtime variables, branches, loops, or preprocessor conditionals in this line range. The chunk is data-like API surface for other driver code that includes this header and uses these defaults when comparing, initializing, or documenting register state.

## APIs and Exposed Constants

The public API is a flat macro namespace of register default values. The main groups visible in this chunk are:

- `smnDWC_E12MP_PHY_X4_NS_X4_1_RAWCMN_*`: the range begins inside the `RAWCMN_DIG_MEM_CMN6_B6` memory-bank table at `R8` through `R31`, then exposes common digital controls such as `DIG_CMN_CTL`, MPLLA/MPLLB bandwidth and spread-spectrum override inputs, and common raw-lane support.
- `smnDWC_E12MP_PHY_X4_NS_X4_1_RAWLANE{0,1,2,3}_*`: four repeated raw lane blocks for PHY instance `X4_1`. Each lane defines defaults for PCS TX/RX override paths, PCS in/out mirrors, adaptation acknowledgements and figures of merit, lane numbering, FSM monitor and fast-calibration controls, always-on AFE/DFE offsets, IRQ request/clear/mask registers, PMA transfer paths, TX/RX FSM controls, LOS/data-enable overrides, and adaptation/off-cancel status.
- `smnDWC_E12MP_PHY_X4_NS_X4_1_SUPX_*`: supervisor/template defaults for PHY instance `X4_1`, including ID/refclock/MPLL override inputs, ASIC input mirrors, analog override outputs, MPLLA/MPLLB power-control timing thresholds, spread-spectrum settings, RTUNE controls, and analog MPLL/background/switch measurement defaults.
- `smnDWC_E12MP_PHY_X4_NS_X4_1_LANEX_*`: a generic/template lane block for `X4_1`, covering ASIC TX/RX override inputs, per-lane TX and RX power states, power-up timing, loopback/BERT registers, RX VCO calibration, CDR/DPLL, adaptation control/status, RX statistics, digital-to-analog TX/RX override outputs, and analog TX/RX measurement/control defaults.
- `smnDWC_E12MP_PHY_X4_NS_X4_1_RAWCMNX_DIG_MEM_CMN{2,3,4,5,6}_B*_R*_DEFAULT`: the largest section in the chunk. It is a dense generated memory-bank table for common PHY micro-register defaults. Most symbols encode common-memory bank/register coordinates rather than semantic field names.
- `smnDWC_E12MP_PHY_X4_NS_X4_1_RAWLANEX_*`: generic/template raw-lane defaults mirroring the concrete `RAWLANE0` through `RAWLANE3` groups for PCS, FSM, AON, IRQ, PMA, and TX/RX control.
- `smnKPFIFO1_*`: defaults for `nbio_lcu_kpfifo_kpfifo1_kpfifo_dir`, including PRI TX FIFO HSCID, per-lane FIFO control for lanes 0-3, and PCS/PMA soft reset.
- `smnKPNP_SNPS1_*`: defaults for `nbio_lcu_kpnp_kpnp1_kpnp_dir`, including hardware/PHY/lane identification, lane request control/status, PMA control, PHY and lane soft reset, and reset control.
- `smnDWC_E12MP_PHY_X4_NS_X4_2_SUP_*` and `smnDWC_E12MP_PHY_X4_NS_X4_2_LANE{0,1,2,3}_*`: the beginning of PHY instance `X4_2`. This chunk covers the `SUP` block, full lane blocks for lanes 0-2, and the first part of lane 3 through `DIG_RX_STAT_STAT_CNT_0_DEFAULT`.

Representative nonzero defaults include PHY ID values (`IDCODE_LO` `0x000074cd`, `IDCODE_HI` `0x00000733`), refclock/MPLL overrides, power-state defaults (`TX_PSTATE_*`, `RX_PSTATE_*`), RX CDR controls, DPLL frequency/bounds, DFE/VDAC offset defaults commonly at `0x00000080`, lane soft reset at `0x000000ff`, and many calibration/timing constants.

## Control Flow

There is no executable control flow. Driver control flow using these constants is outside this chunk. The only ordering visible here is the generated declaration order: common raw-memory defaults, concrete lane defaults, generic lane/common templates, small LCU blocks, then the next PHY instance.

The repeated lane blocks imply a structural flow for consumers: code can select a concrete lane register family (`LANE0`-`LANE3` or `RAWLANE0`-`RAWLANE3`) or use template families (`LANEX`, `RAWLANEX`, `RAWCMNX`) if paired with address-generation logic from companion offset headers.

## State and Data Model

The software state modeled here is compile-time macro data only. The actual mutable state is hardware register state in NBIO/LCU/PCS PHY blocks.

The `_DEFAULT` suffix indicates reset or expected default register values. The values are 32-bit hexadecimal literals, mostly `0x00000000` with many nonzero calibration, timing, power-state, CDR, DPLL, spread-spectrum, and analog offset defaults. A quick count in the requested range shows `0x00000000` is the dominant value, followed by repeated analog centering offsets like `0x00000080`, control enables such as `0x00000001`, and generated memory-table words such as `0x000001af` and `0x000001b6`.

The naming convention encodes hierarchy:

- `smn` prefix: system-management-network register macro family.
- `DWC_E12MP_PHY_X4_NS_X4_{1,2}`: DesignWare E12MP PHY X4 instance.
- `SUP`, `SUPX`, `LANE<n>`, `LANEX`, `RAWLANE<n>`, `RAWLANEX`, `RAWCMN`, `RAWCMNX`: concrete versus template/common sub-blocks.
- `DIG`, `ANA`, `PCS`, `PMA`, `ASIC`, `FSM`, `AON`, `IRQ`, `TX`, `RX`, `CDR`, `DPLL`, `ADPTCTL`, `STAT`: functional register group.

## Dependencies

This file depends on companion generated NBIO register headers for offsets, masks, and field definitions. This chunk provides default values only; it does not define register addresses or field layouts. Consumers must pair these macros with the matching register-address macros from NBIO 6.1 offset headers and, where needed, shift/mask headers.

The DWC PHY groups depend on hardware-specific naming consistency across concrete and template blocks. For example, `LANEX`/`RAWLANEX` defaults mirror per-lane groups and must remain aligned with address-generation rules for lane indexing. The `X4_1` and `X4_2` instances also rely on matching generated offsets elsewhere in the same ASIC register set.

The small `KPFIFO1` and `KPNP_SNPS1` groups depend on LCU KPFIFO/KPNP register definitions not visible in this chunk. They appear between two PHY-instance sections and are not part of the DWC macro prefix.

## Risks

Because these are untyped preprocessor macros, the compiler cannot verify that a default is used with the correct register offset or lane instance. A copy/paste or generated-name mismatch could silently program a wrong PHY, lane, common-memory bank, or LCU register.

The highest-risk defaults are not the zero status fields but the nonzero control and calibration values: MPLLA/MPLLB settings, spread-spectrum controls, TX/RX power states and timing thresholds, CDR/DPLL constants, RTUNE and VCO calibration controls, DFE/VDAC offsets, lane reset defaults, and RX adaptation/statistics controls. Incorrect use could affect PCIe/PCS link training, lane power transitions, clocking, analog calibration, reset sequencing, or diagnostics.

The dense `RAWCMNX_DIG_MEM_CMN*_B*_R*` tables are especially opaque. Their names expose bank/register coordinates but not bit semantics, so review requires cross-referencing hardware specs or the matching generated address/mask files. Automated regeneration drift is a practical risk: a single shifted row or truncated bank sequence could be hard to detect in source review.

## Unresolved Cross-Chunk References

The requested range starts at line 11466 inside `smnDWC_E12MP_PHY_X4_NS_X4_1_RAWCMN_DIG_MEM_CMN6_B6`; registers `R0` through `R7` for the same bank are immediately before this chunk, and earlier `RAWCMN` banks are outside the range.

The chunk ends at line 14274 in the middle of `smnDWC_E12MP_PHY_X4_NS_X4_2_LANE3_DIG_RX_STAT_*`. The remaining lane 3 RX statistic counters, digital/analog override outputs, analog TX/RX defaults, and the following `X4_2_RAWCMN` memory-bank table continue after this chunk.

The meaning of address-block comments and the register offsets for all macros are outside this slice. Runtime consumers that initialize NBIO PHY defaults, manipulate PCIe lane state, or compare reset values must be found in other driver files.
