## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for NBIO 7.7.0. It defines `#define` constants for register field shifts and masks, not executable code. The visible content covers PCIe/BIF configuration-space fields for `DEV0_EPF1_1` and the beginning of `DEV0_EPF2_1`, plus tail definitions from `DEV0_EPF0_1` GPU IOV scheduler vendor-specific DWORDs.

Important symbols follow the pattern:

- `BIF_CFG_DEV0_EPF*_1_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF*_1_<REGISTER>__<FIELD>_MASK`

The `EPF1` block includes standard PCI/PCIe config fields: vendor/device IDs, command/status, revision/class codes, BARs, subsystem IDs, ROM base, capability pointers, power management, PCIe capability, MSI/MSI-X, AER, resizable BAR, DPA, ACS, ATS, PRI/page request, PASID, multicast, LTR, ARI, SR-IOV, 16GT PHY/equalization, lane margining, and VF resize BAR capability fields. Most masks are 8/16/32-bit register bit ranges with `L` suffix constants.

The visible `EPF2` block repeats many standard PCI/PCIe fields and adds SATA-related capability definitions near the end: `SBRN`, `FLADJ`, `DBESL_DBESLD`, `SATA_CAP_0`, `SATA_CAP_1`, `SATA_IDP_INDEX`, and begins `SATA_IDP_DATA` before the chunk truncates. This suggests EPF2 maps a different endpoint/function personality than EPF1, but only the visible definitions should be relied on.

Dependencies are purely preprocessor-level. Consumers are expected to include this header alongside register address headers and use these constants with AMDGPU register access helpers or bitfield composition/extraction macros elsewhere. This file itself declares no types, functions, storage, includes, or build rules in the visible chunk.

Integration role: it is ABI/binary-tooling relevant because the numeric masks and shifts encode hardware register layout. Driver code using these constants can read, write, or decode PCIe configuration registers for AMD NBIO/BIF blocks. The repeated per-function namespaces prevent field-name collisions across endpoint functions.

Risks and gotchas:

- The chunk starts and ends mid-file; the first token and final `#defin` are incomplete, so this excerpt alone is not syntactically complete.
- Manual edits are high risk: a wrong mask or shift can silently corrupt hardware configuration, PCIe capabilities, interrupt setup, SR-IOV state, or error reporting.
- Many fields use identical names across EPF1 and EPF2 with only the prefix changing; copy/paste mistakes between endpoint-function prefixes would be hard to notice.
- Some masks cover reserved fields or full 32-bit words, so callers must know register access semantics outside this header.
- Constants with `L` suffix depend on C integer width rules; typical kernel usage is fine, but tooling that parses these should preserve unsigned/width intent carefully.

Study notes: treat this as generated hardware metadata. Focus on naming structure, endpoint-function prefix, register name, field name, and the shift/mask pair. For decoding, apply `(value & MASK) >> SHIFT`; for writing, clear with `~MASK` then insert `(field << SHIFT) & MASK`. Cross-reference only against visible address/register headers or call sites when available, because this chunk provides bit layout but not register offsets or access policy.
