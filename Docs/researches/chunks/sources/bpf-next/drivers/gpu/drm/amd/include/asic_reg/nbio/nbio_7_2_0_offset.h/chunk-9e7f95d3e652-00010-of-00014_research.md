## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`

This chunk is a generated-style AMD GPU register offset header for NBIO 7.2.0 PCIe bridge/root-port configuration decode blocks. It consists entirely of preprocessor `#define` constants mapping symbolic register names to large hexadecimal register offsets plus companion `_BASE_IDX` constants, almost all set to `5`.

Important visible symbol families:

- `regBIFPLR1_1_*`: tail end of a prior block, covering PCIe lane margining, CCIX capability/control/status, and ESM lane equalization at `20GT` and `25GT`.
- `regBIFPLR2_1_*` through `regBIFPLR5_1_*`: complete repeated blocks for `nbio_pcie0_bifplr{2..5}_cfgdecp`, with comments giving base addresses `0xfffe0000b000` through `0xfffe0000e000`.
- `regBIFPLR6_1_*`: beginning of the next repeated block for base address `0xfffe0000f000`, truncated mid-definition in this chunk.

Each block exposes PCI/PCIe configuration-space style registers: vendor/device IDs, command/status, class/revision, bridge window registers, interrupt fields, capability pointers, power management, PCIe capability, MSI, SSID, MSI map, vendor-specific enhanced capabilities, virtual channel, device serial number, AER, secondary PCIe capability, ACS, multicast, L1 PM substates, DPC, RP PIO logging, ESM, data link feature, 16GT PHY capability, margining, CCIX, and CCIX transport registers.

Several symbols intentionally alias the same address because they represent different fields in the same config dword, for example `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, `DEVICE_CNTL`/`DEVICE_STATUS`, `LINK_CNTL`/`LINK_STATUS`, and many lane control/status pairs. Lane equalization registers are also grouped: two PCIe lane equalization controls per dword for standard PCIe lanes, and four lanes per dword for 16GT/20GT/25GT ESM-style controls.

Dependencies are implicit: this header provides constants for other AMD DRM driver code that performs MMIO/register access through macros or helper functions defined elsewhere. No functions, structs, includes, or conditional compilation are visible in this chunk.

Integration role: this is ABI/binary-tooling-relevant hardware description data. Consumers use these symbolic offsets to address ASIC registers without hard-coding numeric addresses in driver logic. The repeated `BIFPLR*_1` pattern suggests multiple PCIe logical root-port instances sharing the same register layout at offset-spaced address blocks.

Risks and cautions:

- Editing numeric constants is high risk: one wrong offset can make driver code read/write the wrong hardware register.
- Aliased addresses are expected and should not be deduplicated mechanically.
- The chunk begins and ends mid-file, so include guards, generation metadata, related masks/shifts, and neighboring blocks are not visible.
- The very large constants require consumers and tooling to preserve width correctly; truncation to 32-bit types would be unsafe unless the access layer explicitly expects encoded offsets.

Study notes: read this as a register map, not handwritten logic. The main pattern is block repetition with a fixed layout and changing address ranges: `BIFPLR2_1` starts at `0x3fff7bfc2c00`, `BIFPLR3_1` at `0x3fff7bfc3000`, `BIFPLR4_1` at `0x3fff7bfc3400`, and `BIFPLR5_1` at `0x3fff7bfc3800`. The visible register names mirror PCIe capability structures, so PCIe spec terminology is the best guide for understanding symbol meaning.
