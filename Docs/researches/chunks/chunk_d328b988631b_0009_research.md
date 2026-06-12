# Chunk Research: chunk_d328b988631b_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`
Line range: 20330-22710

## Scope

This chunk is a generated AMD NBIO 7.9.0 register shift/mask header slice. It contains C preprocessor constants only: 2,169 `#define` entries in the inspected range, plus register and `addressBlock` comments. There are no functions, structs, enums, runtime branches, or direct MMIO operations in this chunk.

The exported macro API follows the local asic register convention:

- `REGISTER__FIELD__SHIFT` gives the bit offset for a field.
- `REGISTER__FIELD_MASK` gives the field bit mask, generally with an `L` suffix.
- Register grouping is carried by preceding `//REGISTER` comments and address-space grouping by `// addressBlock: ...` comments.

## APIs And Register Groups

The chunk begins in the middle of `BIF_BX1_NBIF_GFX_ADDR_LUT_15`: line 20330 provides only `BIF_BX1_NBIF_GFX_ADDR_LUT_15__ADDR_MASK`; the paired `__ADDR__SHIFT` is immediately before this chunk at line 20329.

The first complete local block covers `BIF_BX1` virtual-function and BIF support registers:

- `BIF_BX1_VF_REGWR_EN`, `BIF_BX1_VF_DOORBELL_EN`, and `BIF_BX1_VF_FB_EN` expose enable bits for VFs 0-30. `BIF_BX1_VF_DOORBELL_EN` also includes `VF_DOORBELL_RD_LOG_DIS` at bit 31.
- `BIF_BX1_VF_REGWR_STATUS`, `BIF_BX1_VF_DOORBELL_STATUS`, and `BIF_BX1_VF_FB_STATUS` mirror per-VF status bits for VFs 0-30.
- `BIF_BX1_REMAP_HDP_MEM_FLUSH_CNTL` and `BIF_BX1_REMAP_HDP_REG_FLUSH_CNTL` define an address field shifted by 2 and masked by `0x0007FFFCL`.
- `BIF_BX1_BIF_RB_*` defines ring-buffer control, base, read/write pointers, writeback address, overflow, interrupt arbitration, FLR reset behavior, and pointer writeback timer fields.
- `BIF_BX1_MAILBOX_INDEX`, `BIF_BX1_BIF_MP1_INTR_CTRL`, BIF pad controls, and VCN GPUIOV config-size fields complete the visible `BIF_BX1` support group.

The `aid_nbio_nbif0_bif_bx_pf_BIFPFVFDEC1` address block starts at line 20784 and provides PF1-side fields:

- Bus master enable status and atomic error logging: `BIF_BX_PF1_BIF_BME_STATUS`, `BIF_BX_PF1_BIF_ATOMIC_ERR_LOG`.
- Doorbell self-ring GPA aperture base/control fields.
- HDP coherency flush/invalidate controls and large `GPU_HDP_FLUSH_REQ` / `GPU_HDP_FLUSH_DONE` bitmaps for CP0-CP9, SDMA0-1, and reserved engines 0-19.
- Transaction-pending status and GFX address LUT bypass.
- Four transmit and four receive mailbox DWORD buffers, mailbox valid/ack control bits, mailbox interrupt enable bits, and `BIF_VMHV_MAILBOX` packed data/valid/ack fields.
- Partition capability and status fields for compute modes (`SPX`, `DPX`, `TPX`, `QPX`, `CPX`) and memory modes (`NPS1`, `NPS2`, `NPS3`, `NPS4`, `NPS6`, `NPS8`).

The `aid_nbio_nbif0_rcc_strap_BIFDEC1:1` address block starts at line 21061 and is the largest part of the chunk. It defines strap fields for PCIe/BIF behavior:

- `RCC_BIF_STRAP0` through `RCC_BIF_STRAP6` cover link generation disable/kill bits, ROM/fuse strap validity, SWUS aperture settings, ASPM/L1/L0s/LDN timers, DLF, PHY 16GT/32GT enablement, S5 access controls, error response behaviors, power-break/deglitch controls, and power-reduction capability/init bits.
- `RCC_DEV0_PORT_STRAP*` covers downstream port identity and PCIe capability straps: device/subsystem IDs, ARI/ACS/AER, interrupt pin, max payload and link width, completion timeout ranges, LTR/OBFF, AER/ECRC controls, PME, ASPM, atomic op routing/blocking, PASID/ATS/PRI enablement, modified TS fields, reset timing, and alternate protocol metadata.
- `RCC_DEV0_EPF0_STRAP*` and `RCC_DEV0_EPF1_STRAP*` define endpoint-function capabilities for function 0 and function 1. Visible fields include MSI/MSI-X, FLR, PME, PASID, ATS, PRI, extended tags, atomic op support, BAR aperture controls, serial number, power/current fields, ASPM optionality, and miscellaneous error/status masks.
- Comments for `RCC_DEV0_EPF1_STRAP20` through `RCC_DEV0_EPF1_STRAP25` appear with no fields in this chunk, indicating reserved or generated-empty register placeholders.

The `aid_nbio_nbif0_gdc_hst_sion_SIONDEC` block starts at line 21794 and defines `S2A_DOORBELL_ENTRY_0_CTRL` through `S2A_DOORBELL_ENTRY_15_CTRL`. Each entry has the same field layout: enable, AWID, fence enable, range offset, range size, 64-bit support disable, range-offset deduction control, and `AWADDR_31_28` value. `S2A_DOORBELL_COMMON_CTRL_REG` adds a common fence-once trigger disable bit.

The `aid_nbio_nbif0_gdc_GDCDEC` block starts at line 22072 and defines GDC/A2S, power, reset, and miscellaneous controls:

- `GDC1_A2S_CNTL_CL0` and `_CL1` map snoop, pass power, response, block-level, data-error, EXOKAY, RDRSP, and static VC behavior.
- `GDC1_A2S_CNTL3_CL0` and `_CL1` provide fail control and response selection bits.
- `GDC1_A2S_CNTL_SW0` through `_SW2`, tag allocation registers, and `GDC1_A2S_MISC_CNTL` define stream/write/read channel mappings, tag allocation, wait-state, urgent, credit-control, write-combine, and retry/LSB behavior.
- `GDC1_SHUB_REGS_IF_CTL`, `GDC1_NGDC_MGCG_CTRL`, reserved registers, doorbell status, ATDMA/S2A miscellaneous controls, early wakeup, and NGDC power-gating master/slave controls expose clock-gating, light sleep, local memory, port, and shutdown behavior bits.

The `aid_nbio_nbif0_gdc_sec_GDCSEC_DEC` block defines `XCC_DOORBELL_FENCE`, a repeated per-XCC doorbell fence bitmap for XCC0 through XCC19.

The `aid_nbio_nbif0_gdc_rst_GDCRST_DEC` block defines reset-related SHUB fields:

- `SHUB_PF_FLR_RST`, `SHUB_GFX_DRV_VPU_RST`, and `SHUB_LINK_RESET`.
- `SHUB_HARD_RST_CTRL` and `SHUB_SOFT_RST_CTRL` with XCD select, mode, reset, done, and reset-type fields.
- `SHUB_SDP_PORT_RST` fields for S2A/A2S SDP port reset control/status, XCD select, reset mode, credit count, and request-gated reset behavior.

The `aid_nbio_nbif0_syshub_mmreg_syshubdirect` block defines Syshub/direct NIC400 and clock controls:

- `HST_CLK0_SW*_CL*_CNTL` and `DMA_CLK0_SW0_CL*_CNTL` expose read/write/QoS/priority mapping and WRR weights.
- `NIC400_1_*_FN_MOD` and `NIC400_2_*_FN_MOD` expose read/write issuing override bits.
- `NIC400_2_ASIB_0_*` and `NIC400_2_ASIB_1_*` provide QoS enable/mode fields, max outstanding transaction limits, combined outstanding limits, AW/AR rate parameters, target flow-control latency, KI flow-control latency, and AW/AR QoS range fields.

The chunk ends in `aid_nbio_iohub_nb_misc_misc_cfgdec`. It includes `NB_NBCFG0_NBCFG_SCRATCH_4`, `NB_CNTL__HWINIT_WR_LOCK`, `NB_SPARE1`, and the first `NB_SPARE2__NB_SPARE2_RW1C_0` through `_13` shift definitions. The rest of `NB_SPARE2` continues after this chunk.

## Control Flow

There is no runtime control flow in this chunk. The control behavior is indirect and compile-time only:

- Client driver code includes this header and uses these macros to construct masks, shifts, and field values for NBIO MMIO/SMN register access.
- Any sequencing, polling, locking, or reset/flush protocol lives in consuming C files, not in this header.
- Repeated register families imply expected driver loops or repeated call sites, such as per-VF enable/status bitmaps, per-doorbell S2A entries, per-XCC doorbell fences, and per-engine HDP flush request/done bits.

## State Model

The macros describe hardware-visible state rather than storing software state:

- Per-VF authorization/state: register-write, doorbell, and framebuffer enable/status bitmaps.
- Flush and coherency state: HDP memory/register flush controls and per-engine flush request/done bits.
- Ring buffer state: enable, base, read/write pointer, overflow, writeback, and reset-related fields.
- Mailbox state: transmit/receive payload DWORDs, valid/ack handshakes, and interrupt enables.
- Partition state: compute and memory partition capabilities plus current partition/NPS mode status.
- Strap state: static boot/configuration values controlling PCIe/NBIO capabilities and feature exposure.
- Doorbell routing state: S2A port range, AWID, fence, 64-bit support, and high-address nibble fields.
- GDC/Syshub fabric state: QoS, outstanding transaction limits, flow-control latency, power-gating, clock-gating, reset, and error mapping controls.
- Northbridge scratch/spare state: scratch register, hardware-init write lock, and spare RW/RW1C bits.

## Dependencies

This header slice depends on the surrounding AMDGPU generated register-header ecosystem:

- Register offsets and address constants are expected to be supplied by companion generated headers, commonly the matching `nbio_7_9_0_offset.h` or equivalent address-definition file.
- Consuming code typically combines these `*_SHIFT` and `*_MASK` definitions with AMD register helpers such as field extraction/set macros or direct bit operations.
- The semantic correctness of these constants depends on the hardware register database that generated the header; the C compiler cannot validate that a mask/shift pair matches real silicon.
- The section is Linux-kernel C compatible and deliberately avoids runtime dependencies by exporting only preprocessor constants.

## Risks And Review Notes

- The chunk boundaries split register definitions. `BIF_BX1_NBIF_GFX_ADDR_LUT_15` is missing its shift macro inside this chunk, and `NB_SPARE2` is missing most remaining shifts and all masks inside this chunk. A merged report must reconcile adjacent chunks before treating those registers as complete.
- Many registers are dense bitfields with overlapping or packed multi-bit masks. Consumers must use the matching shift/mask pair for a field; hand-coded constants risk corrupting adjacent hardware controls.
- The generated names contain hardware-database spellings such as `CHANGE_STATUE`, `TRANSMITTER_PRECODEING`, `MODIFID`, and `INFOR`. These should not be casually corrected in code because consumers may depend on the generated identifiers.
- Several repeated families expose only numbered macro sets instead of aggregate masks or array metadata. Consumers that iterate VFs, XCCs, ports, or ASIB instances must keep loop bounds synchronized with the visible hardware range.
- VF enable/status bitmaps expose VFs 0-30 in these `BIF_BX1` groups, while bit 31 is either absent or reused for another purpose such as `VF_DOORBELL_RD_LOG_DIS`. Assuming 32 VF bits would be wrong for at least the doorbell enable register.
- Empty strap comments for `RCC_DEV0_EPF1_STRAP20` through `_25` may represent reserved addresses or omitted fields. Code should not infer writable fields from the presence of those register comments alone.
- `0xFFFFFFFFL` and other `L`-suffixed masks rely on C integer rules in kernel builds. They are conventional here, but downstream tooling that parses the header outside C may need to normalize the suffix.

## Unresolved Cross-Chunk References

- Lines before 20330 define the rest of the `BIF_BX1_NBIF_GFX_ADDR_LUT_*` sequence and the missing `BIF_BX1_NBIF_GFX_ADDR_LUT_15__ADDR__SHIFT`.
- Lines after 22710 continue `NB_SPARE2`, including shifts 14-31 and the corresponding masks.
- Whole-file consumers and include guards are outside this chunk; this slice alone does not show the file prologue, generated-warning comments, companion include relationships, or final footer.
- Address/offset definitions for every register named here are outside this `_sh_mask.h` file and must be resolved through adjacent generated offset headers during whole-file analysis.
