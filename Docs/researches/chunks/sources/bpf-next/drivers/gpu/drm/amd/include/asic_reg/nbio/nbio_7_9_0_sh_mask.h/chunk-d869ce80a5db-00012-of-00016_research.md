## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for NBIO 7.9.0. It defines `#define` constants for register field shifts and masks, not executable logic. The visible content covers PCIe/NBIO error action controls, poison/syncflood/APML status/control, devind steering, RC SMN indirect access fields, IOMMU L2 cache/control/perf registers, IOAPIC feature bits, and BIF root-complex PCI/PCIe config-space fields.

Important symbol patterns:
- Every field is represented as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Many PCIe port action-control registers share the same layout: `APML_ERR_En`, `IntrGenSel`, `LinkDis_En`, `SyncFlood_En` at bits `0`, `1:2`, `3`, `4`.
- Poison/error handling registers include `POISON_ACTION_CONTROL`, `INTERNAL_POISON_STATUS`, `EGRESS_POISON_STATUS_LO/HI`, masks, severity registers, `APML_STATUS`, `APML_CONTROL`, and `APML_TRIGGER`.
- IOMMU L2 blocks define perf counters, cache controls, invalidation controls, clock/power gating, page-size controls, command processor controls, table-walker controls, credit controls, PPR control, and parity error enables.
- BIF root-complex config symbols mirror PCI/PCIe config structures: vendor/device IDs, command/status, BARs, bridge windows, PM capability, PCIe capability, device/link/slot/root controls, MSI, VSEC, VC, serial number, AER, TLP header/prefix logs, secondary PCIe capability, and per-lane equalization controls.

Dependencies are purely textual/preprocessor-level. Consumers need the corresponding register address header or accessors elsewhere; this file only provides field positions and masks. Integration is likely through AMDGPU register read-modify-write helpers that combine these masks/shifts with register offsets from companion `*_d.h`-style headers.

Risks:
- The chunk starts mid-token (`e PCIE0PortBExtNonFatal...`), so the first visible line is not reliable as complete source context.
- Manual edits are risky because these values encode hardware ABI/register contracts.
- Mask suffixes use `L`; consumers should avoid type-width assumptions when combining with wider expressions.
- Repeated layouts make copy/paste mistakes hard to spot, especially across ports A-G, `PCIE0` vs `NBIF1`, and status/mask/severity register triplets.
- Reserved fields are exposed for some registers; driver code should avoid writing non-documented/reserved bits unless required by validated hardware programming sequences.

Study notes:
- Treat this as hardware documentation embedded in C macros.
- For any register operation, pair `*_MASK` with `*_SHIFT` and preserve unrelated bits.
- The visible chunk groups naturally by `// addressBlock:` comments; those comments are useful anchors for mapping symbols to hardware blocks.
- The BIF config-space section follows PCIe capability ordering closely, making PCIe spec knowledge useful when reading driver code that consumes these fields.
