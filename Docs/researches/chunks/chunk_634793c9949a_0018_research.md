# Chunk Research: chunk_634793c9949a_0018

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 41656-44060

## Scope

This chunk is a generated-style C preprocessor API surface for NBIO 7.7.0 register bitfields. It contains no executable functions, structs, or inline helpers. The public interface is a long sequence of `#define` constants using the common AMD register naming pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the least significant bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the masked bit range for the same field.
- Comment lines mark register names and `addressBlock` group boundaries.

The chunk starts in the middle of `RCC_DEV0_2_RCC_BUS_CNTL`, after its register comment and first two shift definitions. It ends in the middle of `SMN_MST_EP_CNTL5`, before the remaining shift and mask definitions.

## APIs And Register Groups

### RCC DEV0/DEV1/DEV2 Root Complex Control

The chunk covers most of the `RCC_DEV0_2` control block and full analogous `RCC_DEV1` and `RCC_DEV2` blocks:

- `RCC_*_RCC_BUS_CNTL`: PMI disable bits for IO, memory, and bus mastering in upstream/downstream directions; root error logging; poisoned completion logging; downstream primary/secondary completion abort and unsupported request error handling; private max payload and max read request size fields.
- `RCC_*_RCC_FEATURES_CONTROL_MISC`: CRS return, ATC PASID unsupported request behavior, ignore controls for translated memory/page/invalidation unsupported requests, MSI/MSI-X pending clearing behavior, BME pending packet checks, PSN payload checking, ECRC device error reporting, and host poison flag chain checking.
- `RCC_*_RCC_DEV0_LINK_CNTL` and `RCC_*_RCC_CMN_LINK_CNTL`: link down entry/exit, PME blocking in L0s/L1/link-down, L1 idle DMA checking, and virtual link L1 LTR timing.
- `RCC_*_RCC_EP_REQUESTERID_RESTORE`: endpoint requester ID bus/device restore fields.
- `RCC_*_RCC_LTR_LSWITCH_CNTL`: link switch latency value.
- `RCC_*_RCC_MH_ARB_CNTL`: multi-host arbitration mode and fixed priority.
- `RCC_*_RCC_MARGIN_PARAM_CNTL0/1`: PCIe margining capabilities, timing/voltage step counts, offsets, sampling rates, lane count, and sample count.
- `RCC_DEV1_RCC_VDM_SUPPORT` and `RCC_DEV2_RCC_VDM_SUPPORT`: VDM support bits for MCTP, AMPTP, other VDMs, and root-complex-mode route checks. The analogous `RCC_DEV0_2_RCC_VDM_SUPPORT` block begins before this chunk.

The DEV1 and DEV2 blocks are structurally parallel to DEV0, with mostly identical field semantics under device-specific macro prefixes.

### Endpoint PCIe Blocks

Address blocks `nbio_nbif0_rcc_ep_dev0_RCCPORTDEC`, `nbio_nbif0_rcc_ep_dev1_RCCPORTDEC`, and `nbio_nbif0_rcc_ep_dev2_RCCPORTDEC` expose endpoint-side PCIe field definitions:

- Scratch and reserved registers: full 32-bit scratch/reserved masks.
- `EP_PCIE_CNTL`, `EP_PCIE_RX_CNTL`, and `EP_PCIE_RX_CNTL2`: unsupported request reporting/ignore controls, malformed atomic operation handling, LTR invalid PASID behavior, posted request relaxed ordering, PME TLP source selection, error completion filters, poison filtering, and completion handling.
- `EP_PCIE_INT_CNTL` and `EP_PCIE_INT_STATUS`: interrupt enable/status bits for correctable, non-fatal, fatal, user-detected, miscellaneous, and power-state-change events.
- `EP_PCIE_CFG_CNTL`: hidden register decode enables for base and Gen2 through Gen5 configuration spaces.
- `EP_PCIE_TX_LTR_CNTL`: latency tolerance reporting short/long values, requirements, scale fields, and LTR message disabling.
- DPA capability/control blocks: DPA transition latency unit, substate maxima, PME support, latency indicator, enable, initialization, and per-substate power allocation registers 0-7.
- `EP_PCIE_TX_CNTL` and `EP_PCIE_TX_REQUESTER_ID`: completion timeout behavior, completion error status forcing, fallback retry behavior, SCR address translation, and requester ID bus/device/function fields.
- `EP_PCIE_ERR_CNTL`: ECRC error enable/reporting, advanced error reporting, advisory non-fatal controls, malformed TLP severity, poisoned completion severity, unsupported request severity, and ECRC generation/checking.
- `EP_PCIE_LC_SPEED_CNTL`: speed-change management, Gen2/Gen3/Gen4/Gen5 enable bits, and hardware autonomous speed disable.

These macros are intended for driver code that reads or writes endpoint PCIe configuration/control registers through the companion address definitions in adjacent headers or earlier portions of this file.

### Downstream And Downstream-Port PCIe Blocks

For each device 0-2, the chunk contains downstream (`RCC_DWN_DEV*`) and downstream-port (`RCC_DWNP_DEV*`) field sets:

- `DN_PCIE_CNTL`, `DN_PCIE_RX_CNTL2`, `DN_PCIE_BUS_CNTL`, and `DN_PCIE_CFG_CNTL`: downstream unsupported request/malformed atomic controls, invalid PASID ignore, completion abort logging, immediate PMI disable, and hidden register decode enables.
- `DN_PCIE_STRAP_F0`, `DN_PCIE_STRAP_MISC`, and `DN_PCIE_STRAP_MISC2`: strap fields for FLR, atomics, PASID, page request interface, SR-IOV, atomic Egress Blocking, and firmware-loaded LTR support.
- `PCIE_ERR_CNTL`: downstream-port ECRC/advisory non-fatal/advanced error reporting and unsupported request reporting controls.
- `PCIE_RX_CNTL`, `PCIE_LC_SPEED_CNTL`, `PCIE_LC_CNTL2`, `PCIEP_STRAP_MISC`, and `LTR_MSG_INFO_FROM_EP`: relaxed ordering, completion error reporting, no-snoop, CPL error filtering, speed-change/Gen enable controls, lane inversion, surprise-down support, and LTR message information propagated from the endpoint.

### BIF Miscellaneous And NBIF Control Blocks

The `nbio_nbif0_bif_misc_bif_misc_regblk` address block starts at line 42957 and defines BIF/NBIF masks:

- `NBIF_STRAP_BIOS_CNTL`, `MISC_SCRATCH`, `INTR_LINE_POLARITY`, and `INTR_LINE_ENABLE`: BIOS trap, scratch, interrupt polarity, and per-source interrupt enable bits.
- `OUTSTANDING_VC_ALLOC`: outstanding request tracking across VC0, VCN, ISP, PCIE, ACP, GFX, MMHUB, SDP, GSI, and DCEIF paths.
- `BIFC_MISC_CTRL0/1`: miscellaneous BIF fabric controls, including VC enablement, clock gating, timeout, ordering, stall, parity/ECC-related settings, MSI mapping, FC_INIT behavior, force-on fields, arbitration and atomic/stall options.
- `BIFC_BME_ERR_LOG_LB`, `BIFC_RCCBIH_BME_ERR_LOG0/1`: error log fields for BME/request context, including address low bits, PF/function IDs, requester IDs, valid bits, and status or command details.
- `BIFC_LC_TIMER_CTRL`: LC timer low/high fields.
- `BIFC_DMA_ATTR_OVERRIDE_DEV{0,1,2}_F{0_1,2_3,4_5,6_7}`: per-device/per-function DMA attribute override fields for virtual function IDs, physical function IDs, priority/source/client IDs, PASID/PASID validity, and read/write command fields.
- `BIFC_DMA_ATTR_CNTL2_DEV0/1/2`: doorbell/DMA and KIQ ID fields per device.
- `BME_DUMMY_CNTL_0/1`: dummy request size/count/attribute and address controls.
- `BIFC_THT_CNTL`, `BIFC_HSTARB_CNTL`, and `BIFC_GSI_CNTL`: throttling counters, host arbitration mode, GSI VRAM/SDP active-mask and function mapping fields.
- `BIFC_PCIEFUNC_CNTL` and `BIFC_PASID_CHECK_DIS`: per-function PCIe/PASID checking disable bits across device/function combinations.
- `BIFC_SDP_CNTL_0/1/2`, `BIFC_PASID_STS`, and `BIFC_ATHUB_ACT_CNTL`: SDP request class controls, outstanding limits, disconnect hysteresis, PASID status, and ATHUB outstanding activity counters/masks.
- `BIFC_PERF_CNTL_0/1` plus `BIFC_PERF_CNT_*_L32BIT`: enable/reset/select controls and low 32-bit counter value fields for MMIO read/write and DMA read/write performance counters.
- `NBIF_REGIF_ERRSET_CTRL`: control for setting errors on dropped non-PF MMREG requests.
- `NBIF_PGMST_CTRL`, `NBIF_PGSLV_CTRL`, `NBIF_PG_MISC_CTRL`, and `NBIF_HST_MISC_CTRL`: NBIF power-gating master/slave hysteresis, power-gating enable/idleness/FW-exit controls, deep-sleep and clock permission fields, reference-clock timing, endpoint-D3-only behavior, exit override, and host outstanding limits.

### SMN Master Controls

Near the end of the chunk, SMN master endpoint controls define per-device/per-PF masks:

- `SMN_MST_EP_CNTL3`: zero byte-enable write enable bits for EP devices 0-2, PF0-PF7.
- `SMN_MST_EP_CNTL4`: zero byte-enable read enable bits for EP devices 0-2, PF0-PF7.
- `SMN_MST_CNTL1`: disable all-ones data on SMN error responses for upstream and downstream device paths.
- `SMN_MST_EP_CNTL5`: starts per-device/per-PF disable bits for all-ones SMN error response data, but this chunk includes only shifts through `EP_DEV1_PF3`.

## Control Flow

There is no runtime control flow in this chunk. Its behavior is entirely compile-time macro substitution. Driver code elsewhere will combine these constants with register accessors, commonly by shifting values with `__SHIFT`, masking with `_MASK`, and composing read-modify-write sequences.

The ordering of definitions still matters for research context: comments segment the header into address blocks and registers, and paired shift/mask definitions allow downstream code to avoid hard-coded bit positions. No conditional compilation is present in this line range.

## State Model

The state represented here is hardware register state, not C program state. Important state categories visible in this chunk include:

- PCIe root-complex, endpoint, downstream, and downstream-port control state for devices 0, 1, and 2.
- Error reporting and interrupt state for PCIe correctable/non-fatal/fatal/misc/power events, ECRC, malformed TLP, poisoned completion, unsupported request, and BME/SMN error-response paths.
- Link-management and power-management state, including PME blocking, link down entry/exit, LTR timing, DPA substates, Gen2-Gen5 enable controls, NBIF power gating, and clock/deep-sleep permissions.
- DMA and transaction attribute state for per-device/per-function overrides, PASID validity, PF/VF ID selection, command attributes, outstanding limits, and performance counters.
- Per-device/per-PF feature disable/enable state for PASID checks, zero byte-enable SMN reads/writes, and SMN error response data behavior.

Because the file only provides masks and shifts, it does not declare reset values, access permissions, side effects, or synchronization requirements.

## Dependencies

This chunk depends on the surrounding generated register header conventions:

- It must be included by C/C++ source through the full `nbio_7_7_0_sh_mask.h` header, not as an isolated fragment.
- Correct use depends on companion register offset/address definitions, likely in the matching NBIO 7.7.0 offset/header files.
- The macros depend on C preprocessor semantics and integer literal widths. Masks use `L` suffixes such as `0xFFFFFFFFL`, so consumers should avoid assumptions that all masks are signed 32-bit `int`.
- Driver-side helpers elsewhere are responsible for masking, shifting, read-modify-write ordering, locking, and MMIO/SMN access mechanics.

## Risks

- Boundary split: `RCC_DEV0_2_RCC_BUS_CNTL` starts before line 41656, so a report or parser limited to this chunk would miss its register comment and first two shift fields (`PMI_IO_DIS` and `PMI_MEM_DIS`) unless it consults the previous chunk.
- Boundary split: `SMN_MST_EP_CNTL5` continues after line 44060, so this chunk lacks the remaining `EP_DEV1_PF4` through `EP_DEV2_PF7` shifts and all masks for that register.
- Macro-only generated headers are easy to misuse with stale or mismatched address headers. A valid field mask does not guarantee the field exists at the same address on a different ASIC revision.
- Bitfield naming is highly repetitive across devices and functions. Copy/paste or automated substitutions can silently select the wrong device prefix, especially around `RCC_DEV0_2`, `RCC_EP_DEV0_2`, `RCC_DWN_DEV0_2`, and `RCC_DWNP_DEV0_2`.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` can produce signedness surprises on platforms where `long` width/sign handling differs from driver expectations, though Linux build targets usually make this manageable.
- The header provides no validation for mutually exclusive or hardware-sequenced fields. Controls for PCIe link speed, power gating, interrupts, error reporting, and SMN response behavior may require ordering constraints documented outside this file.

## Unresolved Cross-Chunk References

- Previous chunk: needed for the start of `RCC_DEV0_2_RCC_VDM_SUPPORT` and the beginning of `RCC_DEV0_2_RCC_BUS_CNTL`, including the register comment and first fields immediately before line 41656.
- Next chunk: needed to complete `SMN_MST_EP_CNTL5` after line 44060, including the rest of the per-PF shifts and mask definitions.
- Companion address/offset headers: required to map these shift/mask APIs to actual register addresses; this chunk only names register fields.
- Runtime users: not visible here. Cross-referencing driver source is required to identify which of these fields are actively programmed, which are read-only/status-only, and which are unused generated definitions.
