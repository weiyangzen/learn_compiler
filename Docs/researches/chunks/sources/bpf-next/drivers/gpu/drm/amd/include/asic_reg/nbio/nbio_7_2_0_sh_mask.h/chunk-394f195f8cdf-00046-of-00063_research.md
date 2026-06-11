## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO 7.2.0 register bitfield header. It defines C preprocessor macros for register field shifts and masks, mainly for PCIe bridge/root-port configuration space exposed under `BIFPLR0_1` and the beginning of `BIFPLR1_1`.

Important symbols are all macro pairs of the form:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

The visible `BIFPLR0_1` region covers PCIe slot capability/control/status, root control/status, PCIe capability 2 registers, MSI/SSID/MSI map capabilities, vendor-specific and virtual-channel enhanced capabilities, AER error status/mask/severity/logging, ACS, multicast, L1 PM substates, DPC/root-port PIO error logging, ESM/CCIX capabilities, data-link feature capability, 16 GT equalization, margining, and lane equalization controls for 16/20/25 GT. The repeated lane groups define identical layouts for lanes 0-15, usually preset fields such as downstream/upstream TX presets or margining receiver/type/usage/payload fields.

The visible `BIFPLR1_1` region starts a second address block, marked by the comment `addressBlock: nbio_pcie0_bifplr1_cfgdecp`. It begins with standard PCI/PCIe bridge configuration fields: vendor/device ID, command/status, revision/class codes, bus numbers, I/O and memory base/limit windows, bridge control, vendor capability, subsystem IDs, PMI, and PCIe capability fields. The chunk ends mid-definition at `BIFPLR1_1_DEVICE_CAP__ROLE_BAS`, so this is not a complete view of the file.

Dependencies are purely preprocessor-level. No types, functions, or includes are visible here. Consumers are expected to include this header and use the masks/shifts with register read/write helpers elsewhere. The macros encode ABI-relevant hardware layout: changing values would alter how the driver interprets PCIe/NBIO registers.

Integration role: this file acts as the field-definition companion for AMD GPU NBIO register access. It lets driver code extract or compose hardware register values without hard-coded bit constants. The naming convention ties the macros to generated register names, so downstream code likely depends on exact symbol spelling.

Risks and caveats:

- The first visible token is `efine`, showing the chunk starts in the middle of a `#define`; do not treat that as a source typo without seeing the preceding bytes.
- Many fields are status/control bits for PCIe error handling, DPC, ACS, L1 PM substates, ESM, CCIX, and lane equalization. Incorrect masks or shifts could cause silent hardware misconfiguration.
- Several reserved fields are exposed as full-width masks; callers must still respect hardware documentation and avoid writing reserved bits unless explicitly required.
- Repeated lane macros are mechanically similar, so copy/paste or generation errors would be hard to spot by inspection.
- Some names contain duplicated suffixes such as `..._MASK__..._MASK`, which appears intentional for fields named `*_MASK`, not necessarily a bug.

Study notes: read these macros by grouping on the register comment immediately above them. For any field, apply `value & FIELD_MASK` and shift by `FIELD__SHIFT` when decoding, or shift then mask when encoding. The most important visible conceptual groups are PCIe capabilities, AER/DPC error reporting, power management/L1 substates, link equalization, lane margining, and CCIX/ESM high-speed link controls.
