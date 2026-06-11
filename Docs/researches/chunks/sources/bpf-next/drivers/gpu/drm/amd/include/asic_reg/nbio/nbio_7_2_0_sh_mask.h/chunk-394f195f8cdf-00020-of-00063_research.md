## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

Partial view of an AMDGPU NBIO 7.2.0 register shift/mask header. This chunk contains C preprocessor constants only: no functions, structs, includes, or executable logic are visible. It maps hardware register fields to `__SHIFT` bit positions and `__MASK` bitmasks for NBIO/NBIF/PCIe-related blocks.

Important visible register groups:

- `RCC_DWN_DEV2_*` and `RCC_DWNP_DEV2_*`: PCIe downstream/device-2 controls for error reporting, RX handling, link speed straps, link notifications, FLR behavior, hidden config decode, and LTR message info.
- `NBIF_STRAP_BIOS_CNTL`, `NBIF_STRAP_WRITE_CTRL`: strap enable/write-once controls.
- `INTR_LINE_POLARITY`, `INTR_LINE_ENABLE`, `NBIF_INTX_DSTATE_MISC_CNTL`: interrupt polarity, enable, D-state, PMI, and INTx behavior.
- `BIFC_MISC_CTRL0/1`: broad NBIF/BIFC behavior knobs, including DMA/GSI/HST arbitration, atomic handling, PCIe capability protection, BME drop behavior, poison/error reporting, and request attributes.
- `BIFC_BME_ERR_LOG`, `BIFC_RCCBIH_BME_ERR_LOG*`: Bus Master Enable low-condition logging and clear bits across dev/function combinations.
- `BIFC_DMA_ATTR_OVERRIDE_DEV*_F*_F*` and `BIFC_DMA_ATTR_CNTL2_DEV*`: per-device/function DMA PCIe attribute override controls, mostly 2-bit packed fields.
- `BIF_ATOMIC_ERR_LOG_DEV*_F*`, `BIF_DMA_MP4_ERR_LOG`: atomic request error status and clear fields.
- `BIF_PASID_ERR_LOG`, `BIF_PASID_ERR_CLR`, `BIFC_PASID_CHECK_DIS`, `BIFC_PASID_STS`: PASID status/check/clear definitions.
- `NBIF_PGMST_CTRL`, `NBIF_PGSLV_CTRL`, `NBIF_PG_MISC_CTRL`, `NBIF_MGCG_CTRL_LCLK`, `NBIF_DS_CTRL_LCLK`, `NBIF_PWRBRK_REQUEST`: power gating, clock gating, deep sleep, and power break controls.
- `SMN_MST_CNTL*`, `SMN_MST_EP_CNTL*`: SMN master/endpoint behavior, including zero byte-enable read/write, posted-mask, multi-transaction-ID disable, and error-response data behavior.
- `NBIF_*_VWR_*`: virtual wire controls, voltage-change disable/reset/trigger fields, write-trigger controls, and SDP virtual wire endpoint fields.
- `NBIF_SHUB_TODET_*`: SHUB timeout detection enable, AER logging, timer/count, client status/control, and sync-flood controls.
- `BIFC_*_POOLCRED_ALLOC`, `BIF_GMI_WRR_WEIGHT*`: pool credit allocation and weighted round-robin request tuning.
- `HARD_RST_CTRL`, `SELF_SOFT_RST`: hard and self soft reset controls for DSPT, EP, SDP ports, strap reload, shadow reset, sticky reset, and core reset. The chunk ends mid-definition at `BIF_GFX_DRV_VPU_`.

Dependencies are implicit: consumers are C sources/macros in the AMDGPU driver that read/modify/write MMIO/SMN registers using these masks and shifts. This header likely pairs with an address-definition header for the same IP block; this chunk only gives field extraction/update metadata, not register addresses.

Integration role: it is hardware ABI documentation encoded as C macros. Correctness matters because these constants define the bit-level contract between the kernel driver and AMD NBIO hardware. Typical use is `FIELD_GET`, `FIELD_PREP`, or local AMD register helper macros to preserve unrelated bits while setting a specific hardware field.

Risks:

- The file is generated-style and highly repetitive; manual edits are error-prone.
- Some names contain apparent typos such as `OVERIDE`, `PRECEEDINGWR`, and `STSTUS`; these may be intentional hardware-spec spellings and should not be “fixed” without checking all consumers.
- Many registers use status bits paired with clear bits in the upper halfword. Accidentally writing a mask intended for status observation may clear hardware state.
- Several fields are full-width `0xFFFFFFFFL` masks; consumers must avoid shifting or narrowing incorrectly.
- The chunk begins and ends in the middle of the header, so include guards, file provenance, surrounding register groups, and complete final symbol names are not visible.

Study notes: treat each `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` pair as an ABI constant. For any behavioral investigation, search consumers by the register prefix, not just the field name, because the same field pattern repeats across devices/functions.
