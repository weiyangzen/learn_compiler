# Chunk Research: chunk_304fb084171b_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_1_sh_mask.h`
Line range: 8355-10281

## Scope

This chunk is the final slice of the generated NBIF 6.1 shift/mask header. It contains only C preprocessor register-field mask constants plus address-block comments and the closing `#endif` for the `_nbif_6_1_SH_MASK_HEADER` include guard.

The range starts mid-register: line 8355 is the final visible mask for `RCCSTRAPRCCSTRAP_RCC_DEV0_EPF0_STRAP2`, whose comment and other masks are in the previous chunk. The rest of this range covers endpoint-function strap masks, BIF reset/interrupt/D-state masks, BIF misc and RAS masks, PFC and MSI-X table/PBA masks, SYSHUB indirect register masks, and then the header terminator. It has no structs, enums, functions, inline helpers, or executable statements.

Within the requested range there are 1,543 `#define` lines spanning 358 register names.

## APIs And Data Defined

- The public surface is generated macros named `<REGISTER>__<FIELD>__MASK`, each holding a 32-bit mask literal with `L` suffix. These are intended to pair with the `__SHIFT` macros from earlier in the same file and register offsets from `nbif_6_1_offset.h`.
- Endpoint strap masks cover `RCCSTRAPRCCSTRAP_RCC_DEV0_EPF0_*`, `RCCSTRAPRCCSTRAP_RCC_DEV0_EPF1_*`, `RCC_DEV0_EPF2_*` through `RCC_DEV0_EPF7_*`, and `RCC_DEV1_EPF0_*` through `RCC_DEV1_EPF2_*`. They describe PCIe endpoint function identity, revision, function enable, D1/D2 support, SR-IOV, AER/ACS/ATS, MSI/MSI-X, PASID/page-request features, BAR aperture sizing, resize-BAR support, class code, subsystem IDs, SATA IDP, VGA disable, and related strap-controlled capability fields.
- Reset block masks under `bif_rst_bif_rst_regblk` include `HARD_RST_CTRL`, `RSMU_SOFT_RST_CTRL`, `SELF_SOFT_RST`, `GFX_DRV_MODE1_RST_CTRL`, `BIF_RST_MISC_CTRL*`, `BIF_RST_GFXVF_FLR_IDLE`, per-PF `DEV0_PF*_FLR_RST_CTRL`, interrupt status/mask registers, FLR reset registers, D-state value registers, and per-PF D3hot-to-D0 reset controls.
- Misc block masks under `bif_misc_bif_misc_regblk` include scratch and interrupt-line controls, outstanding VC allocation, BIFC misc controls, BME error logs, DMA attribute overrides for PF pairs, virtual-wire change detection/reset/trigger controls, NBIF clock-gating/light-sleep controls, SMN master endpoint controls, SDP controls, performance counters, and self-ring buffer controls.
- RAS masks under `bif_ras_bif_ras_regblk` define interrupt-message, error-injection, error-status, error-mask, bad-page, and VWR-from-IOHUB fields for three BIF RAS leaves plus IOHUB routing.
- PFC masks under `rcc_pfc_amdgfx_RCCPFCDEC` and `rcc_pfc_amdgfxaz_RCCPFCDEC` define LTR message controls, PME restore bits, sticky-restore fields, and auxiliary-power controls for two similarly shaped PFC decode blocks.
- MSI-X masks under `pciemsix_amdgfx_MSIXTDEC` define 32 table vectors. Each vector has `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL` masks; the PBA block then exposes `PCIEMSIX_PBA__MSIX_PENDING_BITS__MASK`.
- SYSHUB indirect masks under `syshub_mmreg_ind_syshubind` define SOCCLK and SHUBCLK deep-sleep controls, deep-sleep timers, bgen bypass/immediate-enable controls, DMA QoS controls, per-client reset/QoS/WRR controls, clock-gating timers, transaction-idle bits for VF0-VF15 and PF, an HP timer, and a scratch register.

## Control Flow

There is no runtime control flow in this chunk. The constants affect behavior only when included by C code or generated register-table macros.

Typical consuming flow is:

1. A source file includes the NBIF 6.1 offset header and, if field updates are needed, this matching shift/mask header.
2. Code reads or writes an NBIF register using a generated `mm...` offset and a SOC15 register accessor.
3. It isolates or updates a field by applying one of these `__MASK` constants, usually with the matching `__SHIFT` macro from the earlier half of this file.
4. Hardware then observes the programmed endpoint capability, reset, interrupt, RAS, MSI-X, PFC, or SYSHUB control state.

Bad constants in this chunk would not change C branch structure directly, but they can redirect read-modify-write operations to the wrong bits. That can change reset sequencing, interrupt masking, PCIe function exposure, MSI-X delivery, RAS handling, power management, or QoS behavior.

## State And Data Effects

- The chunk has no mutable software state and performs no reads or writes.
- Its macros are compile-time data for hardware register field extraction and update.
- Hardware state represented by these masks includes endpoint-function PCI configuration straps, SR-IOV/VF capability advertisement, MSI/MSI-X state, FLR/link/D3 reset controls, interrupt status and mask bits, PF/VF D-state tracking, DMA attributes, virtual-wire events, clock gating and deep-sleep controls, RAS error controls, PFC restore/LTR state, MSI-X vector table entries, and SYSHUB QoS/idle state.
- Many mask groups intentionally mirror repeated hardware instances. Examples include PF0-PF7 reset/D-state registers, VF0-VF15 FLR and transaction-idle bitmaps, PCIEMSIX vectors 0-31, and DMA clock/client control blocks. Consumers may rely on the regular bit layout across these repeated groups.
- Some masks cover full 32-bit register payloads, such as MSI-X vector address/data fields, `SYSHUBMMREGIND_SYSHUB_HP_TIMER`, and scratch registers. Others are narrow single-bit or packed fields.

## Dependencies

- This chunk depends on earlier lines of the same header for the matching `__SHIFT` macros. For example, the masks for endpoint straps, BIF interrupt status, and SYSHUB transaction idle in this chunk pair with corresponding shift definitions earlier in `nbif_6_1_sh_mask.h`.
- It also depends on `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_1_offset.h` for register offsets such as `mm...` symbols. Masks alone are not enough to address registers.
- The file is generated-style ASIC register metadata and follows the same naming contract as nearby NBIF/NBIO register headers. Token-pasting or table-building consumers require exact register and field spellings.
- A repository search in `sources/linux/drivers/gpu/drm/amd` found `nbif/nbif_6_1_offset.h` included by `amdgpu/uvd_v7_0.c`, but did not find a direct C include of `nbif/nbif_6_1_sh_mask.h`. NBIO v6.1 runtime code in `amdgpu/nbio_v6_1.c` uses the parallel `nbio/nbio_6_1_*` headers instead. That makes direct in-tree use of this exact mask header unclear from this chunk alone.
- Runtime register access, when present, would depend on AMDGPU SOC15 accessors such as `RREG32_SOC15`, `WREG32_SOC15`, and field-update helpers/macros outside this file.

## Risks And Invariants

- Numeric mask fidelity is the main invariant. A one-bit error can make a consumer read or update the wrong hardware field while still compiling cleanly.
- Each `__MASK` must stay paired with the corresponding earlier `__SHIFT`. Moving or regenerating only one half of the header can create inconsistent field extraction and insertion.
- Macro spelling is part of the API. The generated double-underscore form, register prefix, field name, function number, VF/PF number, and `__MASK` suffix must remain stable for token-pasting users.
- The chunk starts with a continuation from `RCCSTRAPRCCSTRAP_RCC_DEV0_EPF0_STRAP2`; chunk-local tools should not treat the missing comment or preceding masks as a malformed register group.
- Repeated PF, VF, vector, clock, and client blocks are similar but not identical. For instance PF0 FLR reset control includes additional SOFT_PF/VF fields that PF1-PF7 do not expose in the same way. Mechanical copy or normalization across instances could introduce wrong masks.
- `RCCSTRAPRCCSTRAP_...` and `RCC_DEV...` prefixes coexist for endpoint strap groups. They appear intentional in the generated header; renaming one style to match the other would risk breaking consumers.
- Some macros use lowercase field fragments in generated names, such as `SYSHUB_bgen_socclk_*` and `SYSHUB_bgen_shubclk_*`. Case must be preserved.
- The final line closes the include guard. Any chunk merge or regeneration must preserve this closing `#endif`; otherwise the whole header becomes syntactically incomplete.

## Unresolved Cross-Chunk References

- The beginning of `RCCSTRAPRCCSTRAP_RCC_DEV0_EPF0_STRAP2` is in the previous chunk. This chunk sees only its final `STRAP_PASID_PRIV_MODE_SUPPORTED_DEV0_F0` mask.
- All `__SHIFT` definitions for the masks in this range are outside this chunk, earlier in the same file.
- Register offsets and base-index macros are outside this chunk in `nbif_6_1_offset.h`, so absolute MMIO addresses cannot be resolved here.
- Direct consumers of this exact `nbif_6_1_sh_mask.h` are not visible from the searched C include graph; usage may be absent, indirect, generated, or outside the inspected tree.
- The hardware register database or generator that explains why some endpoint functions expose different strap fields is not present in this source chunk.
