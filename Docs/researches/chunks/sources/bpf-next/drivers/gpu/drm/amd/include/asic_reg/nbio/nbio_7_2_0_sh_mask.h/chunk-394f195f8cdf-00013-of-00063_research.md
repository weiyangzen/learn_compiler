## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for NBIO/PCIe configuration-space decode blocks. It contains only preprocessor constants: `*_SHIFT` bit positions and `*_MASK` bit masks for fields in `BIFPLR5` and `BIFPLR6` PCIe-related registers. The chunk begins in the middle of a prior definition (`b`), so it is a partial view.

Important symbol groups visible here:

- `BIFPLR5_*`: tail of PCIe ESM capability definitions plus Data Link Feature, 16GT PHY/link status, per-lane 16GT equalization, PCIe margining, CCIX, CCIX ESM, and 20GT/25GT ESM per-lane equalization controls.
- `BIFPLR6_*`: starts a new address block comment, `nbio_pcie0_bifplr6_cfgdecp`, defining PCI/PCIe config-space fields for vendor/device ID, command/status, bridge windows, MSI, PCIe capabilities, AER, ACS, multicast, L1 PM substates, DPC, RP PIO, and ESM capability registers.
- Repeated capability-list layouts use common fields: `CAP_ID`, `CAP_VER`, `NEXT_PTR`.
- Repeated lane layouts define lane-specific fields for lanes `0..15`, usually with identical masks and shifts per lane.
- Error handling groups include uncorrectable/correctable AER status, mask, severity, root error command/status, TLP header logs, prefix logs, DPC status/control, and RP PIO status/mask/severity/system-error/exception logs.

Dependencies are purely preprocessor-level. Consumers are expected to include this header and combine these masks/shifts with register reads/writes from AMDGPU DRM/NBIO code. The constants assume fixed hardware register layouts; no functions, structs, includes, or compile-time logic are visible in this chunk.

Integration role: this file is ABI/binary-tooling relevant because it names exact hardware bit positions for PCIe/NBIO register access. Driver code likely uses these macros to decode hardware status, program PCIe link behavior, configure power/error features, and manipulate lane equalization or ESM capabilities without hard-coded literals.

Risks:

- A wrong mask or shift silently corrupts register interpretation or writes the wrong control bits.
- Many similarly named fields differ only by lane number or block prefix (`BIFPLR5` vs `BIFPLR6`), making copy/paste mistakes easy.
- Some field names include duplicated suffixes such as `*_MASK_MASK`, which is intentional naming from register field `..._MASK` plus macro suffix, but can confuse searches and reviews.
- Width varies between 8/16/32-bit conceptual registers while masks are represented as `L` integer literals; call sites must use compatible access widths.
- Because this is a partial chunk, surrounding include guards, generator comments, address definitions, and related register offset headers are not visible.

Study notes: read macro names as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. To extract a value: `(reg & FIELD_MASK) >> FIELD_SHIFT`; to set one, clear the mask then OR `(value << FIELD_SHIFT) & FIELD_MASK`. The most important visible conceptual clusters are PCIe capability traversal, link training/equalization, advanced error reporting, DPC recovery, ACS isolation controls, MSI routing, L1 power management, and ESM/CCIX high-speed link support.
