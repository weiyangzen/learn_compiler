## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`

This chunk is a generated-style AMDGPU NBIO 6.1 register-default header. It contains only C preprocessor `#define` constants mapping SMN/NBIO register symbolic names to reset/default hexadecimal values. The visible portion is dominated by Synopsys/DWC E12MP PHY x4 PIPE/PCS register defaults, plus small KPFIFO/KPNP blocks.

Important symbol patterns:
- `smnDWC_E12MP_PHY_X4_NS_X4_2_*_DEFAULT` and `smnDWC_E12MP_PHY_X4_NS_X4_3_*_DEFAULT`: default values for PHY instances `X4_2` and `X4_3`.
- `SUP_DIG_*`, `SUP_ANA_*`: supervisor/common digital and analog PLL/reference-clock/RTUNE defaults.
- `LANE0` through `LANE3`: per-lane digital/analog TX/RX, power-state, VCO calibration, CDR, DPLL, adaptation, status, and analog override defaults.
- `RAWCMN_DIG_MEM_CMN2` through `CMN6`: large indexed memory/register tables using bank/register names like `B0_R0`.
- `RAWLANE0`, `RAWLANE1`, and earlier `RAWLANEX`: lane PCS/PMA/FSM/AON/IRQ/TX/RX control defaults.
- `smnKPFIFO2_*_DEFAULT`: KPFIFO2 FIFO/reset defaults.
- `smnKPNP_SNPS2_*_DEFAULT`: KPNP PHY control/reset defaults, including nonzero defaults such as `KPNP_PMA_CONTROL1_DEFAULT 0x000000b1`, `KPNP_PMA_CONTROL2_DEFAULT 0x00000004`, `KPNP_LANE_SOFT_RESET_DEFAULT 0x000000ff`, and `REG_RST_CTRL_DEFAULT 0x00000001`.

Dependencies are implicit: this header depends on inclusion by AMDGPU/NBIO register programming code that already knows the corresponding register addresses from sibling `*_offset.h` or similar generated headers. There are no functions, structs, includes, conditionals, or type definitions visible in this chunk.

Integration role: these macros provide canonical reset/default values for low-level GPU NBIO/PHY initialization, diagnostics, register dumps, or generated register tables. The names encode hardware block, PHY instance, lane, sub-block, and field/register identity, allowing driver code or tooling to pair offsets with expected defaults.

Risks:
- The file is highly hardware-specific; changing a literal can alter PHY/PCIe behavior, PLL timing, lane training, reset behavior, or power-state sequencing.
- Many repeated lane blocks have identical values; mechanical edits can accidentally update only one lane or one PHY instance.
- The chunk begins mid-line (`ne smn...`) and ends mid-symbol, so this view is incomplete and cannot confirm header guards, provenance comments, or full macro coverage.
- Large `RAWCMN_DIG_MEM_*` tables look order-sensitive; even if exposed as independent macros, downstream generated code may assume exact naming and values.

Study notes:
- Treat this as generated register data, not hand-authored logic.
- Compare symbols by prefix hierarchy: instance (`X4_2` vs `X4_3`), scope (`SUP`, `LANE`, `RAWCMN`, `RAWLANE`), then block.
- Repeated defaults like `0x00000080`, `0x00000800`, `0x000001af`, `0x000001b6`, and `0x00000001` appear throughout calibration/status tables; they are not self-describing without the matching register spec.
- For audits, diff against adjacent generated headers or hardware XML/register source rather than trying to infer semantics from macro names alone.
