## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO 7.4 register bitfield header. It defines `_SHIFT` and `_MASK` macros for PCIe/BIF configuration-space registers, mostly for SR-IOV virtual functions `VF13`, `VF14`, and part of `VF15`, with the tail of `VF12` visible at the beginning.

Important symbols follow a strict pattern:

- `BIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER>__<FIELD>_MASK`

The visible register groups model standard PCI/PCIe configuration capabilities for each VF: vendor/device IDs, command/status, class/revision fields, BARs, subsystem IDs, ROM base, capability pointer, interrupt line/pin, PCIe capability registers, device/link capability/control/status, MSI/MSI-X, vendor-specific extended capability, AER, ATS, and ARI.

Notable configuration areas:

- PCI command/status bits: memory access, bus mastering, SERR, interrupt disable, parity/abort/error status.
- PCIe device/link control: payload size, read request size, FLR initiation, relaxed ordering, no-snoop, link retrain/disable, ASPM/PM controls.
- PCIe Gen3-style link status/control 2: target speed, equalization status, de-emphasis, compliance controls.
- MSI/MSI-X layout: capability list, message control, address/data registers, masks, pending bits, table/PBA BIR and offsets.
- AER fields: uncorrectable/correctable error status, masks, severity, ECRC controls, header/TLP prefix logs.
- ATS/ARI fields: ATC enable, STU, invalidate queue depth, ARI function group controls.

Dependencies are implicit: this header supplies constants consumed by AMDGPU/NBIO register-access code elsewhere. It does not include functions, types, or direct includes in the visible chunk; consumers are expected to combine these masks/shifts with register reads/writes.

Integration role: this is low-level ABI/hardware-description glue. The macros let driver code manipulate exact PCIe config-space bitfields for AMD NBIO virtual functions without hard-coded literals at call sites. The repeated VF blocks indicate the same PCIe config layout is replicated per SR-IOV VF.

Risks:

- The chunk begins and ends mid-file; the first and last visible lines are incomplete, so do not treat this slice as syntactically standalone.
- Macro names are extremely repetitive; copy/paste or generated-data mistakes could silently map a VF/register/field to the wrong bit.
- Mask width varies between 8, 16, and 32-bit fields but uses `L` constants uniformly; callers must preserve access width and not assume all masks represent full 32-bit registers.
- Reserved fields are explicitly masked in several registers; writing reserved bits from software would be risky unless surrounding code masks values carefully.
- AER, FLR, MSI/MSI-X, ATS, and ARI controls affect device isolation, interrupt delivery, and PCIe error handling, so misuse can cause device reset, lost interrupts, or broken VF behavior.

Study notes: read this as a register map, not business logic. The key skill is recognizing the naming convention and pairing every `_SHIFT` with its corresponding `_MASK`. For a given register update, isolate the field with `MASK`, shift values by `SHIFT`, and preserve unrelated bits. The VF13/VF14/VF15 blocks appear structurally identical in the visible range, which suggests generated duplication for multiple virtual functions.
