## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a generated-style AMD NBIO register field header. It defines C preprocessor constants for bit shifts and masks used to access fields in NBIO / BIF / PCIe configuration-space registers. No functions, structs, control flow, or runtime logic are visible here; its role is symbolic register decoding/encoding for other driver code.

Important visible symbol groups:

- `BIF_CFG_DEV2_EPF0_0_LANE_[5-15]_MARGINING_LANE_CNTL` and `_STATUS`: per-lane PCIe margining fields for receiver number, margin type, usage model, and payload/status payload.
- `BIF_CFG_DEV2_EPF1_0_*` and `BIF_CFG_DEV2_EPF2_0_*`: endpoint function configuration register masks for PCI config header fields, power management, PCIe capabilities, MSI/MSI-X, AER, BAR enhanced capability, power budgeting, DPA, ACS, PASID, and ARI.
- `BIFPLR0_0_*`: PCIe bridge/root-port-like configuration fields, including bus numbering, I/O and memory windows, bridge status/control, ROM base, PMI, PCIe capability, and device control/status.

The main convention is consistent: each register field has a `__SHIFT` value and a corresponding `_MASK`, for example `BIF_CFG_DEV2_EPF1_0_DEVICE_CNTL__MAX_PAYLOAD_SIZE__SHIFT` plus `..._MASK`. Consumers are expected to combine these with register reads/writes, usually by masking and shifting values into or out of MMIO/config-space words.

Dependencies are implicit rather than expressed in this chunk. The file depends only on the C preprocessor, but it is clearly meant to pair with other AMD ASIC register headers that provide register addresses and helper macros. The `// addressBlock:` comments mark generated register blocks such as `nbio_nbif0_bif_cfg_dev2_epf1_bifcfgdecp`, `epf2`, and `nbio_pcie0_bifplr0_cfgdecp`.

Integration role: this header is ABI/hardware-interface relevant. These constants encode the hardware register layout for NBIO 7.7.0; incorrect values would cause driver code to read, write, enable, clear, or report the wrong PCIe/NBIO fields. Areas with operational impact include PCIe link control/status, FLR, MSI/MSI-X programming, AER error handling, ACS/PASID/ARI capability control, BAR sizing, and power-management state.

Risks and cautions:

- The chunk begins and ends mid-file; the first line is a partial macro fragment, and the last visible line is truncated at `#define BIFPLR0`, so completeness cannot be assessed from this view.
- Many EPF1 and EPF2 definitions are mechanically duplicated with only the function prefix changed. Copy-generation mistakes would be hard to notice manually.
- Several masks use high bits, e.g. `0x80000000L`; use sites should avoid signed-width surprises and should operate on appropriately sized unsigned register values.
- Field names ending in `_MASK_MASK` are intentional-looking generated names for fields named `*_MASK`; they are visually noisy and easy to misuse.
- This header does not describe access semantics such as read-only, write-1-to-clear, reset values, or side effects. Callers need the matching register spec or surrounding driver helpers.

Study notes: treat this as a register schema, not logic. When reading driver code that includes it, map each use as `(reg_value & FIELD_MASK) >> FIELD_SHIFT` for reads, and `(value << FIELD_SHIFT) & FIELD_MASK` for writes. The most important visible conceptual blocks are endpoint PCI config emulation/control (`BIF_CFG_DEV2_EPF*`), PCIe capabilities and advanced error reporting, and bridge/root-port config (`BIFPLR0_0_*`).
