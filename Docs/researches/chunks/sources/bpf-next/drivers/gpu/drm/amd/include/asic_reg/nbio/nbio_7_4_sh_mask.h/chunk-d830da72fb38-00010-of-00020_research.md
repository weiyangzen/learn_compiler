## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`

This chunk is a partial view of an AMD GPU NBIO 7.4 register shift/mask header. It defines C preprocessor constants for extracting or setting bitfields in NBIO/BIF/PCIe-related hardware registers. There are no functions or types here, only `#define` symbols following the pattern:

`REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.

Important register groups visible:

- `GDCSOC_RAS_LEAF5_STATUS`, `GDCSOC_RAS_LEAF6_STATUS`, `GDCSHUB_RAS_CENTRAL_STATUS`: RAS/error status bits for received error events, poison/parity detection, generated/propagated error events, and egress stalls.
- `BIF_CFG_DEV0_SWDS0_*`: a large PCI/PCIe configuration-space mapping for device 0 SW downstream port 0, including vendor/device IDs, command/status, bridge windows, PM capability, PCIe capability, link/slot/device control and status, MSI, SSID, VSEC, VC, serial number, AER, ACS, DLF, 16GT, equalization, and lane margining fields.
- `RCC_STRAP*`: strap fields for device ID, revision IDs, function enable, legacy device type, and D1/D2 power-state support.
- `RCC_EP_DEV0_*`, `RCC_DWN_DEV0_*`, `RCC_DWNP_DEV0_*`: endpoint/downstream PCIe control, interrupt, RX/TX, error-reporting, hidden-register decode, LTR, DPA, requester ID, and link-speed strap fields. The same structures appear for both BIFDEC1 and RCCPORTDEC address blocks with `_0_` and `_1_` variants.
- `SHADOW_*`: shadow copies of bridge command, BAR, bus numbering, I/O and memory windows, prefetchable windows, and bridge-control fields.
- `BIFC_MISC_*`, `BIFC_BME_ERR_LOG`, `BIFC_RCCBIH_BME_ERR_LOG0`, `BIFC_DMA_ATTR_OVERRIDE_DEV0_F0_F1`: miscellaneous BIF controls, outstanding VC allocation, error logging for DMA/RCCBIH activity while bus mastering is low, and DMA attribute override fields.

Dependencies are implicit: consumers must combine these masks/shifts with register addresses defined elsewhere and with AMDGPU register read/write helpers. This file supplies bit layout only; it does not define access ordering, locking, reset behavior, or semantic policy.

Integration role is ABI/binary-tooling-relevant because these constants encode the hardware register contract. Driver code can use them to decode PCIe capability state, configure link behavior, mask/report AER errors, manage power-state and latency controls, and inspect RAS/BME fault conditions. Any mismatch between these macros and hardware documentation would cause incorrect MMIO/config-space manipulation.

Risks and sharp edges:

- The chunk begins and ends mid-file; the first visible line is a trailing mask from a previous register, and the final macro is truncated after `BIFC_DMA_ATTR_OVERRIDE_DEV0_F0_F1__TX_SNR_OVERIDE_P_DEV0_F0_MASK`.
- Some names include apparent generated spelling quirks such as `GENN`, `PRECEEDINGWR`, `OVERIDE`, and `STSTUS`; consumers must use exact names.
- Several fields are named `RESERVED` but still expose masks; writing reserved bits is generally risky unless hardware documentation says otherwise.
- Many duplicated per-lane and per-port macros differ only by lane/port index, so copy-paste mistakes are easy.
- Mask widths vary from 8/16-bit PCI config fields to full 32-bit fields; users must preserve unrelated bits during read-modify-write.

Study notes: treat this header as generated hardware metadata. Read symbols by address block first, then by register, then by field. For any write path, pair the `_MASK` with `_SHIFT`, preserve unmodified bits, and verify whether the target register is status, control, strap, shadow, or error-clear style before assuming write semantics.
