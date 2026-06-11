## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for NBIO 7.2.0. It contains only preprocessor constants, mostly `*_SHIFT` and `*_MASK` definitions, used by driver code to read, write, and compose PCIe/NBIO configuration registers without hard-coded bit arithmetic.

Important symbol groups visible here:

- `BIF_CFG_DEV1_RC_*`: root-complex PCIe capability fields for device 1, including Advanced Error Reporting, corrected/uncorrected error status and masks, root error command/status/source ID, secondary capabilities, ACS, Data Link Feature, 16GT PHY/link status, equalization, and lane margining.
- `BIF_CFG_DEV0_EPF0_*`: endpoint function 0 PCI configuration fields for device 0, covering standard PCI config space fields such as vendor/device ID, command/status, revision/class, BARs, subsystem IDs, ROM BAR, interrupt fields, PM capability, PCIe capability, MSI/MSI-X, VSEC, VC, AER, BAR sizing controls, power budgeting, DPA, ACS, ATS, PRI/page request, PASID, multicast, LTR, ARI, SR-IOV, TPH requester, DLF, 16GT PHY/link fields, and lane equalization/margining.
- Repeated per-lane definitions exist for lanes `0..15`, with consistent masks for 8GT equalization, 16GT equalization, and margining control/status.
- Capability-list fields consistently expose `CAP_ID`, `CAP_VER`, and `NEXT_PTR` layouts, matching PCIe extended capability header structure.
- Several full-register payload fields use `0xFFFFFFFFL`, such as TLP header logs, prefix logs, BAR values, MSI masks/pending bits, serial numbers, and multicast bitmaps.

Dependencies are purely preprocessor-level: this header depends on consumers knowing the register addresses from companion ASIC register headers and using these masks with AMDGPU register access helpers/macros elsewhere. This chunk itself defines no functions, types, includes, storage, or build logic.

Its integration role is ABI/hardware-facing: it maps AMD NBIO PCIe configuration bit layouts into C constants. Driver code can combine a `*_MASK` with a `*_SHIFT` to extract or set fields in MMIO/config-space registers. Because these constants describe hardware, correctness is tied to the ASIC register specification rather than normal software invariants.

Risks:

- Any incorrect mask/shift silently corrupts hardware programming or status decoding.
- The many repeated lane and capability definitions make copy/paste or generator errors hard to detect by review alone.
- Some fields have reserved or full-width masks; callers must still respect hardware access rules and not assume writable bits.
- Width varies between 8-bit, 16-bit, and 32-bit-looking masks, but all are macros with `L` literals, so consumers must use appropriate integer types and register widths.

Study notes:

- Treat this as data, not logic. The main thing to learn is the naming convention: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- The chunk transitions from `DEV1_RC` root-complex capability definitions into `DEV0_EPF0` endpoint-function definitions after the `addressBlock` comments.
- PCIe features represented here include AER, MSI/MSI-X, ACS, ATS, PRI, PASID, SR-IOV, LTR, ARI, TPH, DLF, 8GT/16GT equalization, and lane margining.
- Do not infer register offsets from this file chunk; only bit positions and masks are visible here.
