# Chunk Research: chunk_c0ef68a738c8_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_1_sh_mask.h`
Line range: 1-2922

## Scope

This chunk is the opening slice of the generated NBIF 6.1 register shift/mask header. It starts with the AMD MIT-style license and opens the `_nbif_6_1_SH_MASK_HEADER` include guard. The visible API is preprocessor data only: this range defines `__SHIFT` constants for NBIF, PCI/PCIe configuration, root-complex, system-hub, reset, virtualization, doorbell, BACO, strap, and related AMD GPU northbridge interface register fields.

The chunk contains no functions, structs, enums, or executable C statements. Within lines 1-2922 there are 2,118 visible field `#define` entries matching the generated `REGISTER__FIELD__SHIFT` convention. No `__MASK` constants are visible in this requested range; the matching mask half of the `sh_mask` header is later in the file. The chunk also is not a complete standalone header because the include guard closes after later chunks.

## APIs And Data Defined

- The exported macro pattern is `REGISTER__FIELD__SHIFT`, with values expressed as hexadecimal bit positions. Consumers combine these shifts with matching `REGISTER__FIELD_MASK` definitions, read/modify/write helpers, and generated register offsets.
- Lines 25-1030 cover `bif_cfg_dev0_epf0_bifcfgdecp`, the endpoint function 0 PCI configuration and extended capability map. This includes standard PCI config fields (`VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, BARs, power-management capability, MSI/MSI-X), PCIe capability/device/link controls, AER status/mask/severity fields, virtual-channel controls, ACS/ATS/PRI/PASID/TPH/ARI/SR-IOV fields, and AMD GPU IOV vendor-specific capability fields.
- Lines 1032-1120 cover `bif_cfg_dev0_swds_bifcfgdecp`, the bridge/downstream PCI config space fields: bus numbering, IO/memory/prefetchable windows, secondary status, bridge controls, slot capability/control/status, and SSID capability fields.
- Lines 1123-1162 cover `rcc_shadow_reg_shadowdec`, shadow copies of bridge and BAR/programming fields plus `SUC_INDEX`/`SUC_DATA` indirect access fields.
- Lines 1165-1169 cover `bif_bx_pf_SUMDEC`, exposing simple `SUM_INDEX` and `SUM_DATA` shift macros.
- Lines 1172-1309 cover `gdc_GDCDEC`, including A2S control/class maps, response reorder and weighted round-robin controls, GDC clock gating, doorbell ranges for SDMA/IH/MMSCH, doorbell fence control, S2A misc controls, and secondary security-level maps.
- Lines 1312-1576 cover `nbif_sion_SIONDEC`, with repeated SION credit, burst-target, and timeslot registers for CL0 through CL5 plus SION clock-gating override and watchdog/hysteresis controls.
- Lines 1579-1807 cover `syshub_mmreg_direct_syshubdirect`, defining SOCCLK deep-sleep controls, bgen bypass/immediate-enable fields, DMA/HST QoS and reset controls, SYSHUB clock gating and idle status fields, and repeated DMA clock/client control groups.
- Lines 1810-1888 cover `gdc_ras_gdc_ras_regblk`, RAS leaf controls for poison/parity detection, error event signaling, link-disconnect reception, and stall status.
- Lines 1891-1936 cover `gdc_rst_GDCRST_DEC`, reset controls for SHUB PF FLR, GFX mode reset, link reset, PF0 VF FLR bits, hard/soft reset enables, and SDP port reset.
- Lines 1939-2034 cover `bif_bx_pf_SYSDEC`, BIOS/SBIOS scratch registers, RLC/VCE/UVD interrupt control fields, graphics MMIO CAM address/remap entries, CAM enable, and completion controls.
- Lines 2037-2056 cover `bif_bx_pf_SYSPFVFDEC`, indirect MMIO and PCIe/SYSHUB index/data register fields.
- Lines 2059-2087 cover `rcc_dwn_BIFDEC1`, downstream PCIe hidden/config/strap controls, LTR handling, FLR extend mode, bus control, and function-0 strap fields.
- Lines 2090-2114 cover `rcc_dwnp_BIFDEC1`, downstream-port error/rx/link/strap controls and endpoint LTR message info.
- Lines 2117-2238 cover `rcc_ep_BIFDEC1`, endpoint PCIe controls: error/interrupt status and enables, OBFF controls, LTR controls, TX controls, requester ID composition, AER timer-expired bits, RX ignore controls, and link speed straps.
- Lines 2241-2507 cover `bif_bx_pf_BIFDEC1`, core BIF control fields: bus behavior, reset enables, config-register access, interrupt controls, CLKREQB pads and counters, feature-control disables, doorbell controls and interrupts, framebuffer enables, performance counters, transaction-pending fields, BACO controls and timers, VDDGFX aperture compare/stall controls, doorbell global apertures, HDP flush remaps, ring-buffer registers, mailbox index, GPUIOV config sizes, GMI weights, strap write control, and pad controls.
- Lines 2510-2644 cover `rcc_pf_0_BIFDEC1`, root-complex/PF controls for BACO request blocking, reset, vendor-defined message support, peer register ranges, bus and config controls, XDMA apertures, feature controls, bus/devfunc matching lists, peer framebuffer offsets, link controls, requester-ID restore, LTR, and multi-host arbitration.
- Lines 2647-2675 cover `rcc_pf_0_BIFDEC2`, visible MSI-X vector 0 and partial vector 1 fields for GFX MSI-X table programming.
- Lines 2678-2912 cover `rcc_strap_BIFDEC1`, device and endpoint strap fields for port capabilities, equalization, power budget, ACS/atomic/VC/MSI/SSID controls, device/function IDs, class codes, SR-IOV, PASID/PRI/AER/ATS/ACS capability enables, BAR/aperture sizing, ROM and VGA disables, and resize-BAR support for function 0 and early function 1 fields.
- Lines 2915-2922 begin `bif_bx_pf_BIFPFVFDEC1`, defining `BIF_BME_STATUS` and the first three `BIF_ATOMIC_ERR_LOG` shifts before the chunk boundary.

## Control Flow

There is no direct runtime control flow in this chunk. It affects driver control flow indirectly because register access helpers use these constants when they build bitfield updates.

Typical consuming flow is:

1. A driver source includes the NBIF 6.1 offset header and this matching shift/mask header, either directly or through ASIC-specific include glue.
2. The source reads or writes a register using an offset macro such as `mmBIF_DOORBELL_CNTL` or an SOC15 register descriptor.
3. The source extracts, clears, sets, or tests a bitfield using the generated `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` constants.
4. The resulting register write changes PCIe, NBIF, doorbell, reset, BACO, GPUIOV, RAS, or strap-programmed hardware behavior.

The visible source tree contains examples of this macro style in BACO code using `BIF_DOORBELL_CNTL__DOORBELL_MONITOR_EN_MASK` and `BIF_DOORBELL_CNTL__DOORBELL_MONITOR_EN__SHIFT`; the shift definition for that field is in this chunk.

## State And Data Effects

- This file has no mutable C state. Its data is compile-time constant metadata for hardware register fields.
- Runtime state affected by consumers includes PCI command/status bits, PCIe capability and error-reporting state, MSI/MSI-X programming, SR-IOV and GPUIOV state, virtual-function mailbox/interrupt state, doorbell aperture and fence behavior, reset and FLR sequencing, BACO power-state transitions, BIF ring-buffer state, VDDGFX compare/stall windows, RAS poison/parity detection, SYSHUB/DMA QoS, and root-complex strap-derived capability exposure.
- Many repeated fields are instance-indexed by naming convention rather than by arrays. Examples include lane equalization fields for lanes 0-15, SION CL0-CL5 credit/timeslot fields, RAS leaf0-leaf5 controls, PF/VF FLR bits, GPUIOV VF0-VF15 framebuffer fields, and endpoint function strap groups.
- Several macros intentionally use shift `0x0` because the field starts at bit 0 or covers the whole register. This is normal for full-width fields such as scratch/data/index registers and should not be treated as duplication.

## Dependencies

- The matching offset map is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_1_offset.h`; this chunk supplies field positions while the offset header supplies register addresses and base indices.
- The rest of this same `nbif_6_1_sh_mask.h` supplies additional `__SHIFT` definitions after line 2922 and, later, the corresponding `__MASK` constants. Most consumers need both halves for safe read/modify/write operations.
- Consumers are AMDGPU and PowerPlay/NBIF code that use generated SOC15 register-access macros, direct MMIO helpers, and table-driven register sequences. Visible references include BACO sequences that program `BIF_DOORBELL_CNTL__DOORBELL_MONITOR_EN`.
- Semantics depend on the hardware register database used to generate this header. The field names encode hardware contracts such as PCIe spec fields, AMD vendor-specific capability fields, GPUIOV mailbox layout, and BIF/SYSHUB internal control bits.
- Neighbor NBIF headers for other ASIC revisions, such as `nbif_6_3_1_offset.h` and its shift/mask counterpart, expose related but not interchangeable register maps. Similar names across revisions do not guarantee identical offsets, available fields, or bit positions.

## Risks And Invariants

- Exact bit positions are the primary invariant. A one-bit shift error can make a driver write the wrong hardware field while still compiling cleanly.
- Macro spelling is part of the API. Consumers often rely on token-pasted `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names, so renames or prefix changes can break compile-time register tables.
- This chunk has shifts without visible masks. Chunk-local validation must not report missing masks as an error unless it includes the later mask section of the same file.
- Several fields control destructive or security-sensitive hardware behavior: FLR/reset bits, SR-IOV enablement, VF mailbox/interrupt status, doorbell apertures, BACO power-off/exit timers, ATC/PASID/PRI behavior, and error-reporting masks. Incorrect use can hang the GPU, hide hardware errors, break virtualization isolation, or route MMIO/doorbell traffic incorrectly.
- Repeated register families must stay aligned across instances. Copy/paste or generator drift in CL, VF, PF, RAS leaf, lane, or function strap groups may compile but only affect a subset of hardware instances.
- Reserved fields are named and shifted in several places. Consumers should avoid treating reserved fields as programmable features unless the corresponding hardware programming guide requires it.
- Some field names reflect older media blocks (`UVD`, `VCE`) and GPUIOV control surfaces; removing them because a newer source path appears unused would be unsafe for this ASIC-generation contract.

## Unresolved Cross-Chunk References

- The `bif_bx_pf_BIFPFVFDEC1` block starts in this chunk and continues after line 2922. The next line defines `BIF_ATOMIC_ERR_LOG__CLEAR_UR_ATOMIC_REQEN_LOW__SHIFT`, followed by doorbell self-ring GPA aperture, HDP coherency flush, and additional GPU flush/request/status fields.
- The corresponding `__MASK` macros for all visible shifts are outside this chunk and must be checked in later ranges before validating field width or constructing complete read/modify/write semantics.
- The closing `#endif` for `_nbif_6_1_SH_MASK_HEADER` is outside this chunk.
- Absolute register addresses are not visible here; they require `nbif_6_1_offset.h` and the SOC15 base-index machinery.
- Driver call sites for most fields are outside this chunk, so this report identifies potential hardware effects from field names but does not prove which fields are programmed on each ASIC path.
