# Chunk Research: chunk_da39d2d5c55b_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`
Line range: 22609-25025

## Scope

This chunk is a generated AMD NBIF 6.3.1 register shift/mask header fragment. It exposes C preprocessor constants only: every register field is represented by a `__SHIFT` macro and a matching `_MASK` macro. There are no functions, types, storage definitions, inline helpers, or executable control flow in this range.

The chunk starts inside the `BIF_BX_PF1_GPU_HDP_FLUSH_REQ` definition and ends inside `BIF_BX_DEV0_EPF0_VF0_GPU_HDP_FLUSH_DONE`, so both boundary registers require adjacent chunks for complete field coverage.

## API Surface

The public API is the macro namespace consumed by AMDGPU/NBIF register access code. Callers combine these constants with register address definitions from companion headers to construct read/modify/write values, extract fields, poll status bits, and clear sticky hardware status.

Major macro families visible in this chunk:

- `BIF_BX_PF1_*`: PF1 HDP flush request/done, BIF transaction pending, transmit/receive mailbox buffers, mailbox control/interrupt enables, and VM-HV mailbox fields.
- `RCC_STRAP2_RCC_BIF_STRAP*`: strap fields for global BIF behavior, including PCIe generation disables, ROM/VGA/aperture controls, SWUS aperture controls, link/reset behavior, error filtering, power-management behavior, and simulation or compliance bits.
- `RCC_STRAP2_RCC_DEV0_PORT_STRAP*`: device 0 port strap fields covering port identity, physical/link capabilities, lane width, speed, ASPM/LTR/PM behavior, DPC/AER/ACS/ARI/PASID-related capabilities, BAR and access behavior, and port clock/power/reset policy.
- `RCC_STRAP2_RCC_DEV0_EPF0_STRAP*` and `RCC_STRAP2_RCC_DEV0_EPF1_STRAP*`: endpoint function strap fields for device/function IDs, revision IDs, function enables, subsystem IDs, MSI/MSI-X/PME/FLR/atomic/ATS/ACS/AER/PASID/resize BAR support, BAR aperture sizing, doorbell and SR-IOV VF aperture sizing, VF protection, GPUIOV VSEC revision, and related PCIe capability exposure.
- `GDC_DMA_SION_*` and `GDC_HST_SION_*`: SION scheduler/credit constants for DMA and host paths. These define 64-bit burst-target/time-slot/credit-allocation fields split into low/high 32-bit registers across command classes `CL0` through `CL3` for DMA and `CL0` through `CL1` for host, plus control registers for virtual channels, weights, accumulation, priorities, and flush/block behavior.
- `GDC1_*`: GDC interface, queue arbitration, clock-gating, S2A misc, early wakeup, power-gating master/slave, and ATDMA misc controls.
- `GDCSOC_*`: RAS control/status constants for central status, error response control, leaf control/status, and leaf2 miscellaneous controls.
- `SHUB_*`: reset control constants for PF FLR reset, VPU/GFX driver reset, link reset, hard/soft reset, SDP port reset, and reset trailing/misc behavior.
- `GDC_S2A1_S2A_DOORBELL_*`: sixteen repeated S2A doorbell entry control registers and common/status registers. Each port entry exposes enable, AWID, fence, range offset, range size, 64-bit support disable, range-offset deduction, drop enable, and high address nibble fields.
- `A2S_*`: A2S static virtual channel, tag allocation, weighted round-robin, chain behavior, and response priority controls.
- `HST_CLK0_*`, `DMA_CLK0_*`, and `NIC400_1_*`: syshub direct reset-on-FLR/link-reset controls and NIC400 outstanding transaction override bits.
- `BIF_BX_DEV0_EPF0_VF0_*`: VF0 BME status, atomic unsupported-request logging, doorbell self-ring GPA aperture base/control, HDP coherency flush controls, and partial GPU HDP flush request/done definitions.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative:

1. A comment names an address block or register.
2. One or more `__SHIFT` macros assign bit positions.
3. Matching `_MASK` macros assign bit masks for the same fields.

Client code supplies the actual control flow by using these macros in register read/write sequences. Typical inferred flows include requesting an HDP flush and polling the corresponding done bit, writing mailbox payload DWORDs and toggling valid/ack bits, clearing logged BME/atomic status with clear bits, programming doorbell aperture and S2A range fields, or programming reset/strap-derived behavior during device initialization.

## State Modeled

The macros describe hardware register state, not software-owned state. State categories visible in this range include:

- HDP coherency flush state: CP0-CP9, SDMA0-SDMA1, and reserved engine bits for request and completion registers.
- Mailbox state: transmit and receive payload DWORDs, valid/ack handshake bits, interrupt enables, and compact VM-HV mailbox data/valid/ack fields.
- PCIe strap and capability state: boot/strap-controlled feature exposure for global BIF, port, endpoint function 0/function 1, SR-IOV/VF resources, BAR sizing, reset capabilities, power-management, and error-reporting behavior.
- Fabric scheduling state: SION and A2S virtual channel selection, time-slot and burst-target values, pool credit allocation, priority, and weighted scheduling fields.
- GDC power/reset/RAS state: clock/power gating, early wakeup, reset target selection, RAS interrupt/mask/poison/sticky status, and error response behavior.
- Doorbell routing state: per-port S2A doorbell acceptance, address range, AWID, fence generation, dropping, and 64-bit support controls.
- VF0 state: bus-master-enable low detection, unsupported atomic operation logging/clearing, doorbell self-ring GPA aperture base/size/mode, and VF-local HDP flush controls.

## Dependencies

This header fragment depends on the C preprocessor and on the naming conventions of generated AMD ASIC register headers. It is not self-sufficient for register access:

- Register address/offset macros are expected from companion `nbif_6_3_1_*_d.h` or related NBIF headers.
- Consumers need low-level AMDGPU MMIO/SMN helpers to apply these masks and shifts to hardware registers.
- The field meanings depend on NBIF, GDC, SHUB, SION, A2S, RCC strap, PCIe capability, RAS, SR-IOV, and doorbell hardware contracts.
- Several `0xFFFFFFFFL` masks expose full 32-bit payload words and rely on callers to understand split low/high 64-bit register pairs.

## Risks

- Boundary incompleteness: line 22609 begins after the first part of `BIF_BX_PF1_GPU_HDP_FLUSH_REQ`; line 25025 ends before all `BIF_BX_DEV0_EPF0_VF0_GPU_HDP_FLUSH_DONE` masks are shown.
- Generated macro drift is high impact. A wrong bit position or mask could expose the wrong PCIe capability, misconfigure doorbell routing, fail to flush HDP coherency, mishandle reset, or suppress/report incorrect RAS status.
- Many strap fields are security- or isolation-sensitive, especially SR-IOV/VF aperture sizing, VF register protection, PASID/ATS/ACS/AER, GPUIOV, BAR sizing, and doorbell controls.
- Sticky status and clear-bit pairs share a register in several places. Callers must avoid read/modify/write patterns that accidentally write clear bits or drop status.
- The SION, A2S, GDC, and doorbell repeated register patterns make copy/paste or generator errors difficult to spot manually because adjacent entries differ mostly by index.
- Empty comment-only register headings such as `RCC_STRAP2_RCC_DEV0_EPF1_STRAP20`, `RCC_STRAP2_RCC_DEV0_EPF1_STRAP21`, and `RCC_STRAP2_RCC_DEV0_EPF1_STRAP7` indicate registers with no fields emitted in this chunk, or fields outside the chunk/generator scope. Consumers should not infer usable bit definitions from the heading alone.

## Unresolved Cross-Chunk References

- Previous chunk is needed for the start of `BIF_BX_PF1_GPU_HDP_FLUSH_REQ`, including the register heading and early shift fields before line 22609.
- Previous chunk also contains nearby PF1 HDP coherency control definitions preceding the PF1 flush request family.
- Next chunk is needed for the remaining `BIF_BX_DEV0_EPF0_VF0_GPU_HDP_FLUSH_DONE` mask fields after line 25025 and any following VF0 BIF/mailbox definitions.
- Whole-file synthesis should reconcile this chunk with companion address-definition headers to map these shift/mask names to concrete register offsets and with source users to distinguish read-only status bits, write-one-to-clear bits, strap readbacks, and writable programming fields.
