## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO 7.7.0 register field header. It defines C preprocessor constants for register bit shifts and masks, mostly for PCIe bridge/root-port configuration and extended PCIe capabilities. There is no executable logic here; the file is ABI/hardware-interface material used by driver code to construct, extract, and update MMIO/config-space register fields.

Important symbol families visible:

- `BIFPLR0_2_*`: tail end of a PCIe root/bridge block, covering AER corrected/uncorrected error reporting, TLP header/prefix logs, ACS, multicast, L1 PM substate, DPC, ESM, and 16/32 GT link capability/status fields.
- `BIFPLR1_2_*`: start of another similar PCIe bridge/root-port configuration decode block under `addressBlock: nbio_pcie0_bifplr1_cfgdecp`.
- Common pattern is `<REGISTER>__<FIELD>__SHIFT` plus `<REGISTER>__<FIELD>_MASK`.
- Many definitions mirror PCI/PCIe capability layout: vendor/device IDs, command/status, bridge windows, PM capability, PCIe device/link/slot/root capabilities, MSI, SSID, VSEC, VC, AER, ACS, MC, L1 PM, DPC.
- Lane equalization fields repeat for lanes `0..15`, with downstream/upstream TX presets and RX preset hints.
- ESM capability fields enumerate many supported data-rate bits, from `8P0G` through at least `28P0G`.

Dependencies are purely preprocessor-level. The header expects consumers to include it alongside corresponding register address headers and AMDGPU register access helpers. The `L` suffix on constants makes masks long integer constants, which matters for C integer typing but still represents 16- or 32-bit hardware fields.

Integration role: this file is part of the AMD DRM register definition surface. Driver code can use these masks/shifts when reading PCIe/NBIO registers, enabling or disabling features, decoding link status, logging PCIe errors, configuring power-management substates, or handling AER/DPC-style events. The repeated `BIFPLR0_2` and `BIFPLR1_2` blocks suggest parallel hardware instances or ports with nearly identical register layouts.

Risks and caveats:

- This is hardware contract data; incorrect masks or shifts can silently program the wrong bit and cause link, interrupt, power, or error-handling failures.
- The chunk begins mid-definition, so the immediately preceding register context is incomplete.
- Several fields are named `RESERVED`; consumers should avoid writing non-reset values unless hardware documentation explicitly allows it.
- Some masks cover multi-bit fields and require shift+mask handling, not boolean tests.
- Many status registers likely have write-one-to-clear semantics in PCIe-style hardware, but that behavior is not visible in this header and must not be assumed from this chunk alone.

Study notes: read these definitions as a map from named PCIe/NBIO concepts to raw bit positions. The most useful pattern is to group by register comment, then treat each pair of `__SHIFT` and `_MASK` as the canonical encoding for that field. For this chunk, focus on AER/DPC error paths, link equalization/status at 8/16/32 GT, ACS isolation controls, L1 PM substates, MSI layout, and bridge window fields, since those are the areas most likely to interact with kernel PCIe services and AMDGPU NBIO initialization/debug code.
