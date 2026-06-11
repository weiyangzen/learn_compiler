## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`

This chunk is a partial view of a large AMDGPU NBIO 6.1 register-default header. It consists almost entirely of C preprocessor constants named `*_DEFAULT`, mapping hardware register/default-state symbols to fixed hexadecimal values. There is no executable logic, type definition, include directive, or build rule visible in this chunk.

Purpose: provide default reset/programming values for NBIO/DXIO/PCIe PHY and PCS-related registers, especially Synopsys/DWC `E12MP_PHY_X4_NS` blocks, PCS lane groups, KPFIFO, KPNP, and PCIe x16 PCS control blocks. The constants are likely consumed by AMDGPU register programming, debug, or generated register-table code elsewhere, but this chunk itself only exposes the default-value macros.

Important visible symbol groups include:

- `smnDWC_E12MP_PHY_X4_NS_X4_0_*_DEFAULT`: defaults for PHY instance `X4_0`, including `RAWCMNX_DIG_MEM_CMN4/5/6`, raw lane PCS/PMA/FSM/AON/IRQ/TX/RX controls.
- `smnDXIO_*_DEFAULT`, `smnPCS_*_DEFAULT`, `smnMAC_CAPABILITIES*_DEFAULT`: DXIO/PCS linkage, lane-group mapping, aperture, reset, and capability defaults.
- `smnKPFIFO0_*_DEFAULT`: KPFIFO0 transmit FIFO and PCS/PMA reset defaults.
- `smnKPNP_SNPS0_*_DEFAULT`: KPNP hardware/version, PHY/lane request/status, PMA controls, and reset defaults.
- `smnPCS_PCIEX16_*_DEFAULT`: PCIe x16 global controls and per-lane controls `LANE0` through `LANE15`.
- `smnPCS_LANE*_CNTRL1_DEFAULT` and `smnPCS_LANE*_COEFF{1,2,3}_DEFAULT`: repeated per-lane PCIe coefficient defaults, identical across lanes in this chunk.
- `smnDWC_E12MP_PHY_X4_NS_X4_1_*_DEFAULT`: a second PHY instance `X4_1`, with SUP, LANE0-LANE3, RAWCMN, and RAWCMNX memory defaults mirroring much of the `X4_0` structure.

Dependencies are purely preprocessor-level: consumers must include this header and use the macro names directly. The `smn` prefix suggests these correspond to SMN-addressed AMD registers, but this chunk only shows default values, not addresses or bitfield masks. The address-block comments partition the constants by hardware register block and are important for navigation.

Integration role: this file is ABI/binary-tooling-relevant in the hardware sense rather than userspace ABI. Any consumer relying on these constants will program or compare low-level GPU/NBIO register state. Values such as PLL/SSC controls, PHY power timing, CDR/adaptation configuration, reset defaults, PCIe lane numbering, and coefficient tables are sensitive hardware configuration data.

Risks:

- Manual edits are high risk. A one-bit change in these defaults can alter PCIe/PHY bring-up, lane training, reset behavior, or power sequencing.
- The file appears generated or vendor-derived; formatting and naming regularity should be preserved.
- Many lane/register blocks are repetitive but not always semantically identical. Bulk search/replace across `X4_0`, `X4_1`, lane numbers, or `CMN` banks could introduce subtle mismatches.
- The chunk begins and ends mid-file, so include guards, provenance comments, and adjacent macro context are not visible.
- Some macro names are extremely long and differ only by small tokens such as `RAWCMN` vs `RAWCMNX`, `X4_0` vs `X4_1`, lane index, bank, and register number; typo risk is significant.

Study notes: read this as a register-default data table, not algorithmic code. The useful structure is in the naming convention: hardware instance, sub-block, memory bank, register index, and `_DEFAULT` value. For audits, compare patterns across lanes and PHY instances, but treat deviations as potentially intentional unless confirmed against the source register spec or generated-register pipeline.
