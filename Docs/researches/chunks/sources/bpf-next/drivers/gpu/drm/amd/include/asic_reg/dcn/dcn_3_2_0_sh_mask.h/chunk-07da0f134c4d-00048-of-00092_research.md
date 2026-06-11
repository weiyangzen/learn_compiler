## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2.0 ASIC register bitfield header. It defines `#define` constants for register field shifts and masks, mostly 16-bit lane/PHY control fields under `C20_PHY_CR1_*`. The visible region is not executable logic; it is ABI-adjacent hardware interface data used by driver code to encode/decode MMIO or PHY register values.

Important symbol pattern: each register block has field macros named like:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

The visible fields cover several domains:

- RAWLANE AON2/AON3 RX controls: `RX_DISABLE`, `RX_TERM_EN`, `RX_SIGDET_*`, `RX_VREFGEN_MASTER`, override input/output masks.
- AON3 TX calibration and firmware state: `TX_DCC_*`, `MPLLA/MPLLB_*`, calibration done flags, SRAM recovery controls, fast startup flags.
- AON3 RX startup/continuous calibration: `SKIP_RX_*`, DFE/IQ/DCC/reference calibration fields, per-bank calibration/adaptation values, `RX_CAL_DONE`.
- LANEX ASIC interface override/input/output controls: TX/RX loopback, transceiver mode, TX request/reset/data enable/rate/width/P-state, equalization cursor fields, detect-RX status.
- TX power control and timing: `TX_PWRCTL_TX_PSTATE_P0/P0S/P1/P2`, `TX_PWRUP_TIME_*`, `TX_CTL`, `TX_STATUS`.
- TX analog crossbar/status/calibration: `ANA_XF_TX_OVRD_OUT_*`, DCC calibration controls, EQ override/status, analog CREG fields.

Dependencies are implicit: these macros are meant to be included by AMD DRM display/PHY code that knows the corresponding register addresses and uses masks/shifts with register access helpers. The header itself has no includes or functions in this chunk, but consumers must preserve the exact numeric hardware contract.

Integration role: this file bridges symbolic driver code and hardware register layout for DCN 3.2.0. It lets C code avoid hard-coded bit positions when programming link lanes, calibration, signal detect, power states, loopback, DCC, IQ/DFE adaptation, and TX equalization behavior.

Risks:

- Bitfield mistakes are high impact: a wrong mask/shift can silently program unrelated reserved or control bits.
- Many fields are per-bank or per-lane with repetitive names; copy/paste errors are easy to miss.
- Reserved masks are defined but should generally not be written as arbitrary values by consumers.
- Several override-enable fields pair with override-value fields; setting value without enable, or enable without intended value, can leave hardware in confusing diagnostic states.
- The chunk starts and ends mid-file, so include guards, address definitions, adjacent lane groups, and consumer usage are not visible here.

Study notes:

- Treat this as hardware specification data, not business logic.
- Learn the naming hierarchy: `C20_PHY_CR1` -> lane/rawlane block -> digital/analog sub-block -> register -> field.
- Most registers appear 16-bit wide; full masks commonly use `0xFFFFL`, and reserved masks fill unused upper bits.
- Per-bank calibration patterns repeat for banks 0-3; compare masks and shifts before changing anything.
- When reading consumer code, search for the register prefix plus field name, then verify both `MASK` and `SHIFT` are used consistently.
