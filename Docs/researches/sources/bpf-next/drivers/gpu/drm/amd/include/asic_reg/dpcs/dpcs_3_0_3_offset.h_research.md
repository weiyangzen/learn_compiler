# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_0_3_offset.h

Source group: `group-001471-4e4b990494d8`
Grouped report: `Docs/researches/groups/group-001471-4e4b990494d8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_0_3_offset.h`
Purpose: generated AMD GPU register-offset header for DPCS 3.0.3 blocks. It assigns MMIO register addresses and `BASE_IDX` selectors for DisplayPort/DP-alt related transmitter logic, exposing the numeric layout other driver code uses to issue register reads/writes.

Important symbols/configuration:
- `mmDPCSTX0_*` / `mmDPCSTX1_*`: primary DPCS TX register offsets for two replicated instances (`TX_CLOCK_CNTL`, `TX_CNTL`, `CBUS_CNTL`, `INTERRUPT_CNTL`, `PLL_UPDATE_*`).
- `mmRDPCSTX0_*` / `mmRDPCSTX1_*`: larger RDPCS/PHY-facing register banks, including FIFO control, interrupts, SRAM power control, PHY control `PHY_CNTL0..14`, calibration/fuse registers, and DP-alt control.
- `mmDPCSSYS_CR0_*` / `mmDPCSSYS_CR1_*`: CR address/data aliases; these reuse the same raw offsets as `RDPCS_TX_CR_ADDR/DATA`.
- Address blocks document two instances: block 0 at base `0x0`, block 1 at base `0x360`. `BASE_IDX` is uniformly `2`, implying callers combine these offsets with a fixed register base space.

Dependencies:
- Pairs with the companion `*_sh_mask.h` header for field-level access.
- Consumed by AMD DRM register access helpers/macros elsewhere in the tree; this file itself has no code dependencies beyond C preprocessing.

Integration role:
- Acts as the address map layer between higher-level display/PHY control code and hardware.
- Replicated instance naming (`0` and `1`) supports per-link/per-engine programming without recomputing offsets at runtime.

Risks:
- Pure numeric definitions mean any mismatch against ASIC documentation silently targets wrong hardware registers.
- Alias definitions (`DPCSSYS_CR*` sharing offsets with `RDPCS_TX_CR_*`) require callers to use the correct semantic view.
- Large duplicated instance blocks increase maintenance risk if one side is regenerated inconsistently.

Study notes:
- Read this alongside the mask header: offsets answer “where,” masks/shifts answer “which bits.”
- The structure suggests three subdomains: TX frontend, RDPCS/PHY backend, and DPCSSYS CR access.
- The `0x360` stride between instance 0 and 1 is the key pattern for understanding the replicated hardware layout.
