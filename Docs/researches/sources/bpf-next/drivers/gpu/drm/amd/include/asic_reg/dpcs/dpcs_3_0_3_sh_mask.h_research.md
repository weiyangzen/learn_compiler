# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_0_3_sh_mask.h

Source group: `group-001471-4e4b990494d8`
Grouped report: `Docs/researches/groups/group-001471-4e4b990494d8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_0_3_sh_mask.h`
Purpose: generated bitfield-definition header for the same DPCS 3.0.3 register bank. It provides `__SHIFT` and `__MASK` constants so driver code can encode/decode individual control and status bits within the offsets declared in the companion header.

Important symbols/configuration:
- `DPCSTX0_*` / `DPCSTX1_*` fields cover TX clock gating, FIFO enable/start, PLL update handshake, CBUS timing/reset, and interrupt status/masking.
- `RDPCSTX0_*` / `RDPCSTX1_*` fields cover:
  - FIFO/lane enables and soft resets in `RDPCSTX_CNTL`.
  - Clock enables/gating in `RDPCSTX_CLOCK_CNTL`.
  - Error/toggle interrupt reporting in `RDPCSTX_INTERRUPT_CONTROL`.
  - SRAM power-state control in `RDPCS_TX_SRAM_CNTL`.
  - PHY sequencing in `PHY_CNTL0..14`, including reset, power-good, loopback, per-lane TX handshake, term/invert settings, rate/width, MPLLB divider/SSC/fracn settings, and DP-alt/refclk control.
  - Fuse/calibration readouts in `PHY_FUSE0..3` and load values in `PHY_RX_LD_VAL`.
  - Driver/DMCU arbitration in `*_DMCU_DPALT_*` and `*_DPALT_CONTROL_REG`.
- `DPCSSYS_CR0_*` exposes the CR address/data field shape for the shared CR access registers.
- Naming convention is systematic: `<REGISTER>__<FIELD>__SHIFT` and `..._MASK`, suitable for macro composition.

Dependencies:
- Depends logically on matching register offsets from `dpcs_3_0_3_offset.h`.
- Intended for use with generic register-field helpers (`mask`, `shift`, read-modify-write macros) elsewhere; no executable logic here.

Integration role:
- Defines the ABI between AMD display driver code and the hardware bit layout.
- Enables per-lane/per-instance PHY bring-up, power transitions, PLL programming, interrupt handling, and DP-alt coordination through stable compile-time constants.

Risks:
- Generated-field drift is high impact: wrong masks or shifts can corrupt unrelated bits while still compiling cleanly.
- Some names are awkwardly overloaded, for example `..._MASK_MASK` for interrupt-mask fields; call sites must distinguish “bit that masks interrupt” from “C macro for the bit mask.”
- The header exposes many reserved/firmware-arbitrated fields (`*_RESERVED`, DMCU/driver access gating); misuse could violate ownership assumptions.
- The file shows `DPCSTX0_DPCSTX_DEBUG_CONFIG` fields even though no matching offset appears in the provided offset header, suggesting partial-generation asymmetry worth checking before relying on that symbol.

Study notes:
- The repeated `0`/`1` blocks are near-identical; once one instance is understood, the other is mechanically the same.
- The most meaningful areas to study first are `RDPCSTX_CNTL`, `RDPCSTX_CLOCK_CNTL`, `PHY_CNTL3..6`, and `DPALT_CONTROL_REG`, since they expose reset, lane enable, PHY handshake, and ownership flow.
- Fuse and MPLLB fields indicate this header spans both operational control and low-level analog tuning, so callers likely need strict sequencing from higher-level bring-up code.
