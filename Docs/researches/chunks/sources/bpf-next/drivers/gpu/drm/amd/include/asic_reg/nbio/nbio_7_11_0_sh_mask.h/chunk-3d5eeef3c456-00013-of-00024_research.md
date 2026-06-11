## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`

**Purpose:** Partial generated-style AMD NBIO register bitfield header. This chunk defines `__SHIFT` and `_MASK` macros for PCIe/BIF configuration-space registers in NBIO 7.11.0, mainly for `BIF_CFG_DEV0_EPF1_0`, `EPF2_0`, and `EPF3_0` blocks.

**Important symbols/configuration:** The visible macros encode field positions and masks for:
- Per-lane PCIe 16 GT/s equalization presets for EPF1 lanes 5-15: DSP/USP TX preset fields at shifts `0x0` and `0x4`, masks `0x0F` and `0xF0`.
- EPF1 PCIe margining: enhanced capability header fields, port capability/status, and per-lane margining control/status for lanes 0-15 with receiver number, margin type, usage model, and payload fields.
- EPF1 VF resize BAR and RTR timing registers: `VF_BAR_SIZE_SUPPORTED`, `VF_BAR_INDEX`, `VF_BAR_TOTAL_NUM`, `VF_BAR_SIZE`, reset/DL-up/FLR/D3hot-D0 timing fields.
- EPF2 and EPF3 PCI config-space mirrors: vendor/device IDs, command/status, class/revision, BARs 1-6, subsystem IDs, interrupt fields, power management, PCIe capabilities, MSI/MSI-X, SATA capability, vendor-specific capabilities, AER, BAR enhanced capability, power budget, DPA, ACS, PASID, ARI, and RTR fields.

**Dependencies:** This chunk has no functions, includes, types, or executable logic. It depends on C preprocessor consumption by other AMDGPU/NBIO code that knows register addresses and uses these masks/shifts to read, write, or decode register fields. The corresponding address definitions are not visible here.

**Integration role:** The header is ABI/binary-tooling relevant because these constants describe exact hardware register layouts. Driver code can combine a register value with `*_MASK` and `*_SHIFT` to isolate or program fields. The repeated `EPF2_0` and `EPF3_0` namespaces suggest separate endpoint-function PCI config blocks with nearly identical PCIe capability layouts.

**Risks:** Bit accuracy is critical: an incorrect mask or shift would silently affect hardware programming, PCIe capability reporting, error handling, BAR sizing, interrupt setup, ACS/PASID/ARI behavior, or power-management state. The repetitive generated pattern makes manual edits risky, especially for duplicated names like `*_MASK_MASK` in error-mask registers where the field name itself ends in `MASK`. The chunk begins and ends mid-file, so include guards, register address macros, generation provenance, and later EPF3 definitions are not visible.

**Study notes:** Treat this as a hardware contract table, not normal application code. Useful landmarks are the `// addressBlock:` comments, which separate endpoint-function register banks. Most field groups follow PCI/PCIe spec structures: capability list headers use `CAP_ID`, `CAP_VER`, `NEXT_PTR`; AER groups use status/mask/severity triplets; BAR capability/control groups repeat for BAR1-BAR6; MSI/MSI-X groups define message control, address/data, mask, pending, table, and PBA fields.
