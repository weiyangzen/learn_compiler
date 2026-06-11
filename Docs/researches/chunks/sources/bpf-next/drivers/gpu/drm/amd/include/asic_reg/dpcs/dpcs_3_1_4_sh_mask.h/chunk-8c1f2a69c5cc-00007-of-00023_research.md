## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`

This chunk is a generated-style ASIC register bitfield header for AMD DRM DPCS 3.1.4 hardware. It defines `#define` constants for register field shifts and masks, mostly 16-bit register layouts, used by driver code to compose, extract, or update hardware register fields without hard-coded bit arithmetic.

Important symbol patterns:

- `DPCSSYS_CR0_LANEX_DIG_TX_PWRCTL_*`: TX lane power-state controls (`P0S`, `P1`, `P2`), TX power-up timing, DCC DAC control/address/data, TX clock alignment, and TX LBERT controls.
- `DPCSSYS_CR0_LANEX_DIG_RX_PWRCTL_*`: RX power-state controls, RX power-up timing, RX VCO calibration controls/status, CDR controls, DPLL frequency/bounds, LBERT, and RX alignment.
- `DPCSSYS_CR0_LANEX_DIG_RX_ADPTCTL_*`: RX adaptation configuration/status for CTLE, VGA, ATT, DFE taps, slicer controls, DAC selections, adaptation reset, and CR bank access.
- `DPCSSYS_CR0_LANEX_DIG_RX_STAT_*`: RX statistics/counter sampling, match patterns, masks, and statistic control/status fields.
- `DPCSSYS_CR0_LANEX_DIG_ANA_*`: analog TX/RX override outputs, calibration controls, status, termination, EQ, DCC, signal detect, scope, slicer, and MPHY-related fields.
- `DPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_*`: PCS cross-function TX/RX override inputs/outputs, PCS input/output views, ATE override controls, lane number, loopback, adaptation acknowledgement/FOM, and termination controls.
- `DPCSSYS_CR0_RAWLANEX_DIG_FSM_*`: FSM override/status, fast-calibration bypass/enable flags, CR locks, DCC status, OCLA controls, and calibration status bits.
- `DPCSSYS_CR0_RAWLANEX_DIG_IRQ_CTL_*`: one-bit IRQ status/clear/mask fields for RX/TX reset, request, rate, pstate, adaptation, lane mode, phase calibration, loopback, and DCC-on-demand events.
- The chunk transitions into `addressBlock: dpcssys_cr1_rdpcstxcrind`, beginning `DPCSSYS_CR1_SUP_DIG_*` definitions for supervisor/reference-clock and MPLL HDMI/divider overrides.

Dependencies are implicit preprocessor consumers: no includes, types, functions, structs, or runtime logic are visible here. Driver code elsewhere likely combines these macros with register-address headers and read/modify/write helpers. The `_SHIFT` values give bit positions; `_MASK` values give already-positioned masks, generally with `L` suffix constants.

Integration role: this file is ABI/binary-tooling-relevant because it encodes exact hardware register bit layouts. Any mismatch between shift/mask definitions and the silicon/register spec can cause incorrect MMIO or indirect register programming. The register groups cover PHY/lane bring-up, power sequencing, calibration, adaptation, debug, IRQs, and test/ATE paths, so these constants sit on critical display-link initialization and diagnostics paths.

Risks and gotchas:

- The chunk starts mid-token with `define DPCSSYS...` rather than `#define`; this may be only a chunk-boundary artifact, but in the visible text it would be invalid C if present literally.
- Reserved fields are explicitly named and masked. Callers should preserve reserved bits unless hardware documentation says otherwise.
- Many registers expose override-enable plus override-value pairs; setting value bits without the matching `*_OVRD_EN` field may have no effect, while setting override enables incorrectly can bypass normal PCS/PMA/FSM control.
- Several status/clear IRQ registers are one-bit fields with separate `_CLR` variants; confusing status bits with clear bits can lose events.
- Similar names differ only by block or direction, e.g. `PCS_XF_*` vs `PMA_XF_*`, `OVRD_IN` vs `OVRD_OUT`, `P0/P0S/P1/P2`; copy-paste mistakes are easy.

Study notes: treat this as a hardware map, not algorithmic code. Read symbol names left to right: subsystem/block, lane/raw-lane, digital/analog, functional unit, register, field. For any actual programming sequence, pair these masks with the corresponding register-address header and the driver’s register access helpers, then verify whether the field is control, status, override, clear-on-write, or reserved before use.
