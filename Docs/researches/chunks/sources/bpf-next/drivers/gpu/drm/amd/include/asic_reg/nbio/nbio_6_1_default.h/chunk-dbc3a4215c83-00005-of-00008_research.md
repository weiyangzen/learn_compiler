## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`

This chunk is a generated-style AMDGPU NBIO register-default header. It consists almost entirely of C preprocessor constants mapping NBIO/PHY-related register symbolic names to reset/default 32-bit hex values. The visible region covers large portions of Synopsys/DWC `E12MP_PHY_X4_NS` PCIe PHY default programming for instances `X4_1` and start of `X4_2`, plus small KPFIFO/KPNP blocks.

Important symbol families:

- `smnDWC_E12MP_PHY_X4_NS_X4_1_*_DEFAULT`: default values for the first visible x4 PHY instance.
- `RAWLANE0` through `RAWLANE3`: per-lane PCS/PMA/FSM/AON/IRQ/TX/RX defaults. The four lanes repeat nearly identical values, e.g. TX override defaults `0x5b`, RX override defaults `0x8c`, PMA lane override defaults `0x3`, TX FSM control `0xde`, RX LOS mask `0x107`.
- `RAWLANEX` and `LANEX`: generic lane template defaults used after explicit lane instances.
- `SUP` / `SUPX`: supervisor/common PHY defaults, including IDCODEs, reference clock overrides, MPLL A/B overrides, spread-spectrum clocking defaults, RTUNE defaults, and analog defaults.
- `RAWCMN*` / `RAWCMNX*`: dense common-memory banks, apparently indexed as `B<n>_R<n>`, with many non-zero initialization words and zero-filled trailing banks.
- `KPFIFO1_*`: small FIFO-related defaults, all zero in this chunk.
- `KPNP_SNPS1_*`: KPNP/PHY control defaults, including `KPNP_PMA_CONTROL1_DEFAULT 0x000000b1`, `KPNP_PMA_CONTROL2_DEFAULT 0x00000004`, lane soft reset default `0xff`, and reset control default `0x1`.
- `X4_2_*`: a second x4 PHY instance begins near the end, with similar supervisor and lane defaults but different visible IDCODE values: `SUP_DIG_IDCODE_LO_DEFAULT 0x000074cd`, `SUP_DIG_IDCODE_HI_DEFAULT 0x00000733`.

Dependencies are purely preprocessor-level: there are no functions, structs, includes, types, or conditional compilation visible in this chunk. Consumers elsewhere are expected to include this header and reference these macros when comparing, initializing, dumping, or documenting NBIO 6.1 register reset values.

Integration role: this file is ABI/binary-tooling-relevant because these symbolic constants encode hardware register reset state for AMD NBIO/PCIe PHY blocks. Driver code or register tooling can use them as authoritative constants without embedding magic numbers directly. The `smn` prefix suggests SMN-addressed register naming, but this chunk only shows defaults, not register addresses or bit fields.

Risks:

- The file appears machine generated; hand edits are high risk because names and values must match hardware specifications.
- Many lane blocks are repetitive. A single wrong copied value in one lane could be hard to notice in review.
- Defaults such as reset, IRQ mask, PLL, SSC, RX/TX power, and calibration timing values may affect hardware bring-up if used for programming rather than passive documentation.
- The chunk starts mid-line/mid-file and ends mid-definition, so header guards, provenance comments, includes, and complete surrounding context are not visible.

Study notes:

- Read macro names hierarchically: `smn` + block/instance + sub-block + register + `_DEFAULT`.
- `RAWLANE0..3` are explicit per-lane defaults; `RAWLANEX`/`LANEX` look like shared lane template defaults.
- `SUP`/`SUPX` covers common PHY supervisor state, while `RAWCMN*` banks look like packed common-memory/register-bank initialization tables.
- Most status/counter fields default to zero; notable non-zero defaults cluster around PLL/clock setup, TX/RX power states, RX adaptation, slicer/DFE offsets, reset bits, and IDCODEs.
