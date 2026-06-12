# Chunk Research: chunk_e256567612a1_0034

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 80305-82627

## Scope

This chunk is a generated AMD NBIO 7.7.0 register shift/mask header segment. It contains preprocessor constants only: each register field is represented by a `__SHIFT` macro and a matching `__MASK` macro. There are no C functions, data structures, runtime branches, or direct register accesses in this range.

The range begins in the middle of the `BIFP2_0` PCIe-port macro series at `BIFP2_0_PCIEP_STRAP_MISC`, contains the complete `nbio_pcie0_bifp3_pciedir_p` address block, then begins the `nbio_pcie0_bifp4_pciedir_p` address block and stops at the first field of `BIFP4_0_PCIE_RX_CREDITS_ALLOCATED_P`.

## APIs

The public API exposed by this chunk is the macro namespace consumed by AMDGPU/NBIO code and generated register accessor helpers. The macro naming contract is:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for packing or extracting a field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for preserving, clearing, or extracting a field.

Visible register families include:

- `BIFP2_0_*` tail registers for PCIe straps, L1 PM substates, link-control extensions, save/restore, TX replay/credits, and flow-control advertised credits.
- `BIFP3_0_*` full PCIe directory block, including port control, requester ID, error control, RX control, physical/transaction error injection, link control/training/width/speed/state, equalization coefficients, clock gating, L1 substates, TX credit/replay state, and flow-control credit advertisement.
- `BIFP4_0_*` initial PCIe directory registers through the first `PCIE_RX_CREDITS_ALLOCATED_P` field.

The chunk does not define register addresses. It supplies field layout constants that must be paired with address/register-name definitions from sibling generated headers or adjacent chunks.

## Control Flow

There is no executable control flow. Any behavioral effect comes from external code using these constants in read-modify-write sequences. The field groups imply hardware control paths for:

- PCIe link training and negotiation: `LC_TRAINING_CNTL`, `LC_LINK_WIDTH_CNTL`, `LC_SPEED_CNTL`, `LC_SPEED_CNTL2`, `LC_STATE0` through `LC_STATE5`.
- Power management: `LC_L1_PM_SUBSTATE*`, ASPM/L1.1/L1.2 override fields, CLKREQ/refclk handling, and T-power-on/FCH target-address fields.
- Equalization and loopback: `LC_FORCE_COEFF*`, `LC_FORCE_EQ_REQ_COEFF*`, `LC_BEST_EQ_SETTINGS`, loopback EQ fields in `LC_CNTL8`/`LC_CNTL9`.
- Transaction/link-layer flow control: RX/TX credit allocation, advertised credits, initial credits, replay state, ACK latency, FC P/NP/CPL and VC1 fields.
- Error handling and test injection: `PCIE_ERR_CNTL`, `PCIEP_ERROR_INJECT_PHYSICAL`, `PCIEP_ERROR_INJECT_TRANSACTION`, BCH ECC controls, and NAK counters.

## State

All state represented here is hardware register state, not in-memory software state. Fields are mostly 32-bit register subfields with masks ending in `L`. Important state classes include:

- Static strap/configuration state, such as lane reversal, E2E prefix support, OBFF/LTR support, CCIX support, lane negotiation, receiver detect bypass, compliance, and BCH ECC enablement.
- Link-controller state and policy bits, including active/inactive powerdown behavior, recovery timers, dynamic lane handling, refclk request behavior, and equalization/training policy.
- Status/counter fields, including RX expected sequence number, vendor status/data, TX replay counters, TX credits status, NAK counter, lane status, and link state registers.
- Fault and injection controls, including error reporting suppression, generated CRC/poison/ECRC errors, AER private masks, and physical/transaction-layer injected error selectors.

The `BIFP3_0` block is structurally parallel to the surrounding `BIFP2_0` and `BIFP4_0` blocks. Consumers likely select among these namespaces based on PCIe port instance.

## Dependencies

This header segment depends on the C preprocessor and on exact macro spelling. External code is expected to combine these masks/shifts with register address definitions from related generated AMD headers, commonly the matching `*_d.h` or offset/address header for the same ASIC block.

Dependencies visible from the chunk:

- Address block comments identify `nbio_pcie0_bifp3_pciedir_p` at line 80932 and `nbio_pcie0_bifp4_pciedir_p` at line 82457.
- `BIFP2_0_*`, `BIFP3_0_*`, and `BIFP4_0_*` macros share repeated field layouts, so generated-code consistency across adjacent port instances is a dependency.
- Fields reference PCIe concepts such as ASPM, L1 substates, LTR, OBFF, CCIX, AER, DPC, PASID, TPH, VC1, FCH, EIEOS, FTS, SKP, DLLP, TLP, ECRC/LCRC, and BCH ECC. Correct interpretation depends on PCIe/NBIO hardware documentation.

## Risks

- This is generated hardware-interface data; a single wrong shift or mask can corrupt unrelated bits during register programming.
- The chunk begins and ends inside larger repeated port blocks. A consumer or merger that treats this range as a complete logical unit could miss preceding `BIFP2_0` definitions or following `BIFP4_0` fields.
- Many fields are control bits for low-level PCIe training, power, and error handling. Incorrect use can cause link retraining failures, broken low-power transitions, lost error reporting, or intentional error injection in production paths.
- Macro names are long and similar across port instances. Copy/paste mistakes between `BIFP2_0`, `BIFP3_0`, and `BIFP4_0` would compile but target the wrong register namespace.
- Several masks represent multi-bit fields; callers must clear with the mask and shift values into position rather than OR raw unshifted values.

## Unresolved Cross-Chunk References

- The `BIFP2_0` block starts before line 80305. This chunk only covers its tail, beginning at `BIFP2_0_PCIEP_STRAP_MISC`; earlier `BIFP2_0` port, RX, LC, and link-management definitions are in a previous chunk.
- The `BIFP4_0` block continues after line 82627. This chunk stops after `BIFP4_0_PCIE_RX_CREDITS_ALLOCATED_P__RX_CREDITS_ALLOCATED_PD__SHIFT`, so the matching `PH` shift/masks and later BIFP4 registers are in the next chunk.
- Register address constants and any accessor macros are outside this chunk. This report cannot confirm address offsets or which driver paths consume each field.
- The repeated `BIFP3_0` layout appears generated from the same template as neighboring port instances, but exact equivalence with `BIFP2_0` and `BIFP4_0` requires adjacent chunks.
