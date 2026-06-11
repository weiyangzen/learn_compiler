## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for NBIO 2.3, focused on `BIF_CFG_DEV0_EPF0_1_*` PCI/PCIe configuration-space fields. It contains only C preprocessor constants: each register field is represented by a `__SHIFT` value and a matching `_MASK` value used by driver code to extract, test, or compose bitfields.

Important visible symbol families:

- Standard PCI config fields: `COMMAND`, `STATUS`, revision/class IDs, cache line, latency, header/BIST, BARs, subsystem IDs, ROM BAR, interrupt line/pin, min grant/max latency.
- PCI capability blocks: vendor capability, PMI/PM power management, PCIe capability, MSI/MSI-X, device/link capability/control/status, PCIe capability v2 fields.
- Advanced PCIe features: AER uncorrectable/correctable status/mask/severity, ECRC controls, TLP header/prefix logs, resizable BAR, DPA, ACS, ATS, PRI/page request, PASID, multicast, LTR, ARI, SR-IOV, TPH requester, data link feature, 16GT PHY, lane equalization, and margining.
- Virtualization/GPU IOV-specific VSEC fields: `...GPUIOV...` macros cover VF enable/count, interrupt enable/status for GFX/UVD/UVD1/VCE/HVVM mailbox events, PF FLR reset control, HVVM mailbox data/ack/valid bits, context/FB accounting, per-VF framebuffer size/offset entries, scheduler offsets, and scheduler payload doublewords.

Dependencies are purely compile-time: this header depends on consumers knowing the matching register addresses and access helpers elsewhere. The constants are ABI/binary-tooling relevant because they encode hardware register layouts and PCIe config bit positions; changing them changes how the driver interprets MMIO/config-space values.

Integration role: AMDGPU NBIO/BIF code can include this file to avoid hard-coded shifts and masks when reading/writing GPU PCIe configuration and virtualization registers. The regular naming pattern lets register helper macros or generated accessors combine `FIELD__SHIFT` and `FIELD_MASK` consistently.

Risks:

- The file is likely machine generated; manual edits are high risk and can silently corrupt hardware programming.
- Many masks are 16-bit or 32-bit but use `L` suffix, so consumers should use appropriately sized unsigned arithmetic to avoid sign/width surprises on unusual build contexts.
- Some names encode duplicated suffixes such as `...MASK_MASK`; that appears intentional from field names ending in `MASK`, but can confuse searches and reviews.
- This chunk begins mid-definition and ends truncated, so include guards, includes, earlier register families, and the final macro completion are not visible here.

Study notes: read these macros as a hardware map, not executable logic. For any field, extract with `(value & FIELD_MASK) >> FIELD__SHIFT`; when composing, shift first and then apply the mask. The visible structure mirrors PCIe capability ordering, making it useful for mapping AMD NBIO behavior to PCIe features such as AER, SR-IOV, ATS/PASID/PRI, lane equalization, and GPUIOV mailbox/interrupt plumbing.
