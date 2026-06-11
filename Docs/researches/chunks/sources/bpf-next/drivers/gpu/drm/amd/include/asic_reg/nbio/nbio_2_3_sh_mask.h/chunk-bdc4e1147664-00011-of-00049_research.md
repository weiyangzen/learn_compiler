## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`

Partial view of a generated-style AMDGPU NBIO 2.3 register bitfield header. This chunk defines only C preprocessor constants: `__SHIFT` bit positions and `__MASK` values for PCI/PCIe configuration registers under `BIF_CFG_DEV0_EPF1_*` and the start of `BIF_CFG_DEV0_EPF2_*`.

Important symbol families visible:
- `BIF_CFG_DEV0_EPF1_PCIE_*`: EPF1 PCIe extended capability fields for DPA, ACS, ATS, PRI/page request, PASID, multicast, LTR, ARI, SR-IOV, TPH, DLF, 16GT PHY/link equalization, lane margining, VF resize BAR, and GPU IOV vendor-specific capability data.
- `BIF_CFG_DEV0_EPF1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*`: GPU IOV virtualization fields, including VF enable/count shadow state, interrupt enable/status bits for GFX/UVD/UVD1/VCE and HVVM mailbox events, soft PF FLR, mailbox DW0-DW2, context/FB allocation, scheduler offsets, P2P-over-XGMI enablement, and per-VF framebuffer size/offset registers for VF0-VF30.
- `BIF_CFG_DEV0_EPF2_*`: beginning of EPF2 PCI config-space definitions: vendor/device IDs, command/status, class/revision, BARs, ROM, interrupt pins, PMI, PCIe capability, MSI/MSI-X, SATA capability, vendor-specific capability, AER error status/mask/severity, BAR resize capability, power budget, and beginning of DPA fields.

Dependencies are purely preprocessor-level. No functions, structs, includes, or register access helpers are visible in this chunk. These constants are intended to be used by AMDGPU register read/write code elsewhere to extract or compose hardware register fields.

Integration role: this file maps NBIO PCIe configuration-space and extended-capability bit layouts into stable symbolic names. It is ABI/binary-tooling-relevant because masks and shifts encode hardware-visible register layouts; incorrect values would affect PCIe capability reporting, virtualization/SR-IOV behavior, AER handling, link training diagnostics, MSI/MSI-X setup, BAR sizing, and GPU IOV mailbox/control paths.

Risks:
- Highly repetitive generated data; manual edits are error-prone.
- Several fields use full-width masks such as `0xFFFFFFFFL`; callers must use compatible unsigned widths to avoid signed/shift surprises.
- Some visible names preserve apparent spec/source typos, e.g. `TPH_REQR_EXTND_TPH_REQR_SUPPORED`; consumers must use exact macro names.
- The chunk starts and ends mid-file, so address definitions, include guards, helper macros, and the rest of `EPF2_PCIE_DPA_LATENCY_INDICATOR` are not visible.
- EPF1/EPF2 duplicate many PCIe capability layouts with only endpoint/function prefixes changed; copy/paste or generator drift would be hard to spot without comparing against the register spec.

Study notes: read the macro name from left to right as `register__field__SHIFT/MASK`. To extract a field, mask the register value then shift by the paired `__SHIFT`; to compose a field, shift then mask. The EPF1 section is especially relevant for GPU virtualization and VF resource partitioning, while the EPF2 section begins with more conventional PCI/PCIe config-space capability definitions.
