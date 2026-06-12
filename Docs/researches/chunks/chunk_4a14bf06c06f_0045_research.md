# Chunk Research: chunk_4a14bf06c06f_0045

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 106924-109394

## Scope

This chunk is a generated AMD NBIO 7.2.0 register shift/mask header slice. It contains C preprocessor `#define` constants and address-block/register comments only. There are no functions, structs, enums, inline helpers, conditionals, or executable statements in this range.

The visible slice defines 2,138 `#define` lines. The constants follow the generated register-field convention:

- `REGISTER__FIELD__SHIFT` gives the starting bit position.
- `REGISTER__FIELD_MASK` gives the bit mask, usually with an `L` suffix.
- Address-block comments divide the constants by hardware decode region.

The chunk starts mid-register inside `RCC_EP_DEV0_3_EP_PCIE_RX_CNTL` at line 106924 and ends at the final visible mask for `BIFPLR0_1_SLOT_CAP` at line 109394. Both boundaries therefore require adjacent chunks for full logical-register coverage.

## APIs

The API surface is a set of preprocessor symbols consumed by AMDGPU NBIO register programming code. These macros provide bitfield layouts; register addresses are not defined in this file slice.

Major address blocks and register families visible here:

- `nbio_nbif0_rcc_dwn_dev0_BIFDEC1`: downstream PCIe reserved/scratch/control/config/RX/bus/config-decode/strap fields, including hidden-register decode enables, FLR extension mode, immediate PMI disable, AER completion-timeout RO disable, and downstream strap fields.
- `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1`: downstream-port PCIe error reporting, RX ignore/timeout controls, link-speed strap enables, link-control notification disables, multi-function strap, and LTR message information from endpoint.
- `nbio_nbif0_rcc_dev0_epf0_BIFPFVFDEC1[13440..14975]`: endpoint function RCC error logs, doorbell aperture enables, config memory size/reserved registers, and IOV function identifier/enable fields for three repeated function instances.
- `nbio_nbif0_rcc_dev0_BIFDEC1`: RCC device-level controls for SR-IOV errors, BACO request disable, doorbell aperture reset, vendor-defined-message support, PCIe margining parameters, GPUIOV/host VM/console IOV controls, peer register and framebuffer windows, bus number/devfn lists, XDMA apertures, feature controls, link controls, requester-ID restore, LTR switch latency, and multi-host arbitration.
- `nbio_nbif0_bif_bx_BIFDEC1`: BIF_BX strap, MM indirect access, bus/coherency controls, scratch registers, reset/link train controls, interrupt controls, pad controls, BIF feature/doorbell controls, doorbell interrupt state/clear/disable fields, FB access enables, BACO controls/timers, NBIF GFX address LUT entries, per-VF register-write/doorbell/FB enable and status bitmaps, HDP flush remap, BIF ring-buffer registers, mailbox index, GPUIOV config sizes, and low-power pad/memory-control fields.
- `nbio_nbif0_bif_bx_pf_BIFPFVFDEC1`: PF-only BME/atomic error logging, self-ring doorbell GPA aperture, HDP coherency flush/invalidate controls, GPU HDP flush/invalidate request and done bitmaps for CP, SDMA, and reserved engines, transaction-pending state, mailbox message buffers/control/interrupts, and VM/HV mailbox flags.
- `nbio_nbif0_gdc_GDCDEC`: GDC/NGDC SDP, SHUB interface, MP4SDP, MGCG, power-gating, DPM, doorbell range, doorbell fence, S2A arbitration, early wakeup, and clock/power-control fields.
- `nbio_nbif0_rcc_dev0_epf0_BIFDEC2`: GFX MSI-X vector table fields for vectors 0-3 across three repeated instances, including message address low/high, message data, vector mask bit, and pending-bit-array fields.
- `nbio_pcie0_bifplr0_cfgdecp`: PCI/PCIe configuration-space fields for vendor/device ID, command/status, class/revision, bridge windows, interrupt/bridge control, vendor/PMI/PCIe capability lists, device capability/control/status, link capability/control/status, and the visible slot capability fields.

Two address-block comments, `nbio_iohub_nb_nbcfg_nb_cfgdec` and `nbio_iohub_nb_pciedummy0_pciedummy_cfgdec`, appear in this range without any field definitions between them.

## Control Flow

There is no runtime control flow in this chunk. The declarative ordering is:

1. Finish the visible part of endpoint PCIe RX control and link-speed strap definitions.
2. Define downstream RCC and downstream-port RCC PCIe controls.
3. Define endpoint-function RCC PF/VF decode fields.
4. Define device-level RCC controls and peer/bus/devfn/link fields.
5. Define BIF_BX global, per-VF, ring-buffer, mailbox, BACO, LUT, doorbell, and pad-control fields.
6. Define PF-only BIF_BX HDP, doorbell, mailbox, and transaction fields.
7. Define GDC/NGDC power, clock, credit, doorbell, and DPM fields.
8. Define endpoint-function GFX MSI-X vector fields.
9. Start PCIe bridge/root-port configuration-space fields under `BIFPLR0_1_*`, ending inside slot capability.

Consumer control flow lives in source files that include this header, pair these constants with register offsets, read/modify/write MMIO registers, and preserve or update fields with mask/shift helpers.

## State

The chunk stores no software state. It describes packed hardware register state that other driver code can read or write.

Visible state categories include:

- PCIe error handling and reporting state: UR/AER controls, RX ignore fields, completion-timeout disables, error status/clear/disable fields, device status bits, bridge secondary status, and atomic/BME error logs.
- Link and capability state: PCIe link speed straps, link notification disable bits, link capability/control/status fields, FLR extension mode, LTR switch latency, requester-ID restore, PCIe device capability/control/status, power-management capability/status, and slot capability fields.
- SR-IOV and virtualization state: endpoint-function IOV identifiers, IOV enable bits, GPUIOV region/config sizes, host VM enable, console IOV mode/offset/stride, per-VF register-write/doorbell/FB enable bitmaps, per-VF status bitmaps, and VM/HV mailbox handshakes.
- Doorbell and interrupt state: global and PF doorbell controls, self-ring aperture base/size/mode, doorbell interrupt status/clear/disable fields, doorbell range registers for SDMA/IH/VCN/RLC clients, GDC doorbell status, and doorbell fence enables.
- Power and reset state: BACO controls and exit timers, reset enables, link train enable, NGDC MGCG/power-gating/early-wakeup controls, SHUBCLK DPM controls/counters/weights, S5 memory-power controls, and pad controls for reset, power, refclk, clock request, wake, VAUX, and power brake signals.
- Addressing and coherency state: RCC config apertures, peer register/framebuffer ranges, NBIF GFX address LUT entries and bypass, HDP coherency flush/invalidate request/done fields, HDP flush remap addresses, and BIF ring-buffer base/read/write pointers.
- Mailbox and MSI-X state: PF mailbox transmit/receive buffers and valid/ack control, VM/HV mailbox interrupt/data/ack fields, GFX MSI-X message addresses/data/mask bits, and MSI-X pending-bit arrays.

Many registers expose one bit per client or VF. Examples include `BIF_BX2_VF_REGWR_EN`, `BIF_BX2_VF_DOORBELL_EN`, `BIF_BX2_VF_FB_EN`, corresponding status registers, and the PF HDP request/done bitmaps for `CP0`-`CP9`, `SDMA0`-`SDMA1`, and reserved engine slots.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` directly includes `nbio/nbio_7_2_0_sh_mask.h`, so this macro surface is part of the NBIO v7.2 driver contract.
- The matching offset definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`. This chunk defines field layout, not register addresses or base indices.
- Consumers depend on AMDGPU register access and field composition helpers outside this chunk to combine `*_MASK` and `*__SHIFT` constants safely.
- Hardware behavior depends on the NBIO 7.2.0 register specification or generator database. This header does not encode reset values, read/write attributes, write-one-to-clear behavior, side effects, or required sequencing.
- Several visible register groups are repeated across PF/VF/function instances or per-client bitmaps. Correct use depends on matching the macro prefix with the correct register address and instance.

## Risks

- Numeric fidelity is the primary invariant. A wrong mask or shift silently targets the wrong hardware bits while still compiling.
- This is macro-only API surface with no type checking. Callers must clamp values to field width before shifting, or use field helpers that apply the mask.
- The range includes many sensitive controls: reset, link training, FLR timing, BACO power-off/exit, hidden register decode, HDP flush/invalidate, doorbell aperture/fence, MSI-X vector masking, and error clear/disable bits. Incorrect writes can break PCIe enumeration, interrupt delivery, coherency, power management, or virtualization isolation.
- Reserved and full-width fields such as scratch/reserved/config memory/mailbox/data registers have broad masks. Whole-register writes can clobber reserved or side-effectful state unless consumers use documented sequences.
- Repeated macro families are easy to confuse: `_EN` versus `_STATUS`, `_REQ` versus `_DONE`, `_FLUSH_ONLY` versus `_INVALIDATE_ONLY`, PF versus global BIF_BX, and the repeated `_1`/`_2` endpoint-function/MSI-X instances.
- Some address blocks in this slice are empty, which may be intentional generator output. Consumers should not infer missing hardware solely from the absence of field macros in this chunk.
- The start and end cut through logical register groups, so chunk-local completeness checks will report false gaps for `RCC_EP_DEV0_3_EP_PCIE_RX_CNTL` and `BIFPLR0_1_SLOT_CAP`.

## Unresolved Cross-Chunk References

- `RCC_EP_DEV0_3_EP_PCIE_RX_CNTL` begins before line 106924. This chunk only includes part of its shift definitions and the corresponding masks for visible fields; earlier fields such as the register comment and initial RX-control fields are in the previous chunk.
- `BIFPLR0_1_SLOT_CAP` likely continues after line 109394 only if following chunks define subsequent PCIe capability registers; this chunk contains all visible fields for slot capability but stops before any next register comment.
- The `nbio_nbif0_rcc_dev0_epf0_BIFDEC2` MSI-X vector table starts here with vectors 0-3 only. Any additional vectors, MSI-X table metadata, or related interrupt plumbing must be resolved in adjacent chunks or offset/source files.
- The PCIe configuration-space block starts at `BIFPLR0_1_VENDOR_ID` inside this range and continues past the visible `BIFPLR0_1_SLOT_CAP` group in later chunks.
- Absolute register addresses, per-instance base mapping, reset defaults, access permissions, and sequencing constraints are outside this mask header chunk and require `nbio_7_2_0_offset.h`, NBIO v7.2 driver code, and hardware documentation.
