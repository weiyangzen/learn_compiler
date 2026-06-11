## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`

Partial header defining AMD NBIO 4.3.0 register bitfield metadata as C preprocessor macros. This chunk is entirely declarative: each register field gets a `__SHIFT` and `__MASK` constant, used by driver code to pack, unpack, test, and update hardware register values without hard-coded bit positions.

Important symbol families visible here:

- `PSWUSCFG0_*`: PCI bridge-style configuration fields for bus numbering, I/O and memory window base/limit registers, secondary status, prefetchable memory upper bounds, and subsystem ID capability.
- `BIF_CFG_DEV0_RC_*`: root-complex configuration fields mirroring bridge/slot structures, including `SLOT_CAP`, `SLOT_CNTL`, `SLOT_STATUS`, and subsystem ID capability.
- `BIF_CFG_DEV0_EPF0_*`: endpoint function 0 PCI/PCIe config-space fields: vendor/device IDs, command/status, revision/class/header/BIST, BARs, ROM BAR, interrupt fields, PCIe capability, device/link capability/control/status, MSI/MSI-X, AER, VC, serial number, ACS, PASID, multicast, LTR, ARI, SR-IOV, DLF, PHY 16GT, margining, resizable BAR, VF resizable BAR, and 32GT link controls.
- `BIF_CFG_DEV0_EPF0_VF0_*`: virtual function 0 equivalents for standard PCI config and PCIe capability fields; the chunk ends while defining `VF0_DEVICE_CAP2`.

Dependencies are implicit rather than expressed with includes in this chunk. Consumers need matching register address definitions elsewhere, plus common AMDGPU bitfield helpers that apply masks/shifts. The `L` suffix on masks means these constants are C long integer literals; users should still operate with appropriate fixed-width register types, typically 32-bit values.

Integration role: this file is part of AMDGPU ASIC register support. It gives the driver a generated ABI-like contract with the NBIO hardware register layout. Code that configures PCIe links, BAR sizing, SR-IOV, MSI/MSI-X, AER, ACS/PASID, link equalization, margining, and power-management capabilities can use these names instead of duplicating PCIe bit encodings.

Risks:

- This is hardware-description data; an incorrect mask or shift can silently corrupt unrelated register bits.
- Many register groups repeat with similar names across PF/VF, RC/EP, BAR indices, and lanes 0-15, making copy/paste misuse easy.
- Some fields are control/status or write-one-to-clear style by PCIe convention, but this header only exposes bit locations; access semantics must come from the register spec or caller context.
- The chunk is partial and starts/ends mid-file, so include guards, surrounding address macros, and later VF definitions are not visible.

Study notes: read macro names structurally: `REGISTER__FIELD__SHIFT` gives the low bit, and `REGISTER__FIELD_MASK` gives the occupied bit range. The visible section maps closely to PCI/PCIe config-space capability layouts, with AMD-specific prefixes identifying NBIO/BIF address blocks and function instances. For driver changes, prefer existing helpers that combine these constants, and verify whether the target register is 8-, 16-, or 32-bit before applying a full-width mask.
