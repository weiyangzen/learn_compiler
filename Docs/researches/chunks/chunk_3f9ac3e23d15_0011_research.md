# Chunk Research: chunk_3f9ac3e23d15_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`  
Line range: 24639-27082

## Scope

This chunk is a generated register field shift/mask section for AMD NBIO 7.7.0 PCIe bridge logical root blocks. It starts in the middle of `BIFPLR4_COMMAND`, covers most of the `nbio_pcie1_bifplr4_cfgdecp`-style field definitions, then switches at line 26926 to `addressBlock: nbio_pcie1_bifplr5_cfgdecp` and begins the corresponding `BIFPLR5_*` PCI/PCIe configuration-space definitions. The file exports C preprocessor constants only; there are no functions, structs, inline helpers, storage definitions, or executable statements in this slice.

## APIs And Exported Surface

The exported API is the macro namespace consumed by AMDGPU/NBIO code when extracting or composing hardware register fields. Each register field has a `__SHIFT` macro and a matching `MASK` macro, using the generated naming pattern:

- `BIFPLR4_<REGISTER>__<FIELD>__SHIFT`
- `BIFPLR4_<REGISTER>__<FIELD>_MASK`
- `BIFPLR5_<REGISTER>__<FIELD>__SHIFT`
- `BIFPLR5_<REGISTER>__<FIELD>_MASK`

The `BIFPLR4` section exposes standard PCI bridge config fields and PCIe capability fields: command/status, revision/class/header/BIST, BARs, subordinate bus numbering, I/O and memory windows, capability pointers, subsystem IDs, PM capability/status, PCIe device/link/slot/root capability and status registers, MSI/SSID/MSI map, vendor-specific capabilities, virtual channel resources, device serial number, AER status/mask/severity/logging, secondary PCIe enhanced capability, ACS/MC/LTR/ARI/DPC/DLF/PHY16GT/margining/CCIX/ESM capability fields, and per-lane equalization/margining definitions.

The `BIFPLR5` section begins the same generated pattern for another bridge/root-port-like block. Within this chunk it includes vendor/device IDs, command/status, revision/class/header/BIST, BARs, subordinate bus numbering, I/O base/limit, secondary status, memory and prefetchable memory windows, upper prefetchable windows, and the first two shift fields of `BIFPLR5_IO_BASE_LIMIT_HI`.

Representative field groups:

- Lines 24639-24788 finish basic `BIFPLR4` PCI bridge config-space masks, including command bits, status bits, class/header/BIST fields, BARs, bus numbering, I/O and memory aperture fields, interrupts, and bridge extension control.
- Lines 24789-25025 define capability-list, power-management, PCIe device/link/slot/root capability and status masks.
- Lines 25026-25234 cover PCIe device/link/slot second-generation fields, MSI and SSID capability fields, vendor-specific capability headers, VC resource controls/status, and device serial number registers.
- Lines 25235-25435 define AER enhanced capability lists, uncorrectable/correctable error status, masks, severity controls, AER control, TLP header logs, root error command/source ID, and TLP prefix logs.
- Lines 25436-25665 cover secondary PCIe capability, lane error status, lane 0-15 base equalization controls, ACS, multicast capability/control/address/block/overlay BAR fields, and LTR fields.
- Lines 25666-25841 define ARI, DPC capability/status/source, root-port PIO status/mask/severity/system-error/exception fields, and PIO header/prefix logs.
- Lines 25842-26279 define ESM enhanced capability list, headers, status/control, and ESM capability bitmaps for advertised data-rate support from 2.5 GT/s through 28.0 GT/s.
- Lines 26280-26408 define Data Link Feature and PHY 16GT capabilities, 16GT link status/parity status, and per-lane 16GT downstream/upstream transmit preset fields.
- Lines 26409-26711 define PCIe margining capability/status and lane 0-15 margining control/status fields.
- Lines 26712-26924 define CCIX capability/header/status fields plus per-lane ESM equalization controls for 20GT and 25GT rates and CCIX optimized TLP format support.
- Lines 26926-27082 begin `BIFPLR5`, mirroring the early PCI bridge config register field masks from `BIFPLR4`.

## Control Flow

There is no runtime control flow in this chunk. Inclusion-time behavior is limited to preprocessor symbol definition. Downstream control flow is external: driver code includes this header and uses the macros with register read/write helpers or field extraction helpers defined elsewhere. The order of definitions reflects hardware register layout, not call order.

## State And Data Model

The only state represented here is hardware register bit layout encoded as constants. The data model is a flat mapping from `(block, register, field)` to a bit offset and bit mask.

Important state categories visible in the chunk:

- PCI command/status state for I/O, memory, bus mastering, error reporting, interrupts, and conventional status flags.
- PCI bridge aperture state for BARs, subordinate bus numbers, I/O base/limit, memory base/limit, prefetchable base/limit, and upper 32-bit window portions.
- PCIe capability state for device control/status, link capability/status, slot capability/control/status, root control/capability/status, and second-generation device/link/slot status.
- Interrupt and capability-chain state through MSI, MSI map, SSID, vendor-specific, VC, ACS, MC, LTR, ARI, DPC, DLF, PHY, margining, CCIX, and ESM enhanced capability headers.
- Error and logging state through AER uncorrectable/correctable status, mask, severity, root command/source, TLP header logs, TLP prefix logs, and root-port PIO logs.
- Per-lane link tuning state for 16 lanes, including PCIe equalization presets, 16GT presets, PCIe margining commands/status payloads, and CCIX/ESM 20GT/25GT presets.

The macros do not indicate access type, reset values, side effects, read-clear behavior, or register addresses. Those are expected to come from sibling offset/default headers and hardware documentation.

## Dependencies

This header slice depends only on the C preprocessor. It has no include statements in the chunk and no direct type or function dependencies. Practical consumers depend on matching register-offset definitions from related generated NBIO 7.7.0 headers, usually files in the same `asic_reg/nbio` family that define register addresses and possibly defaults.

The macro naming is tied to AMDGPU register access conventions. Call sites normally combine these `*_MASK` and `*__SHIFT` constants with register read/modify/write helpers, bitfield extraction helpers, or generated register tables. Correctness therefore depends on the corresponding address macros using the same `BIFPLR4`/`BIFPLR5` block semantics.

## Risks And Edge Cases

- The chunk starts at line 24639 after the `BIFPLR4_COMMAND` shift definitions and the first two command masks. A reviewer using only this chunk would miss `IO_ACCESS_EN` and `MEM_ACCESS_EN` masks and all command shift definitions for that register.
- The chunk ends at line 27082 in the middle of `BIFPLR5_IO_BASE_LIMIT_HI`; the two mask macros appear after the chunk. Any merged report must join the next chunk to avoid treating this register as shift-only.
- The generated names are long and repetitive. Copy/paste or generator drift risks are highest in per-lane groups where each lane should preserve identical field layout but lane-specific macro names.
- Some field names include doubled semantic suffixes such as `*_MASK__..._MASK` for mask-register fields. This is consistent with generated style but can be confused with the macro's own `_MASK` suffix in manual searches.
- `0xFFFFFFFFL` and other `L`-suffixed constants are preprocessor integer constants whose exact signedness can vary by platform ABI. In Linux kernel usage this is normally handled by unsigned register types and masks, but manual arithmetic should avoid sign-extension assumptions.
- The macros define bit positions and masks only. They do not encode whether fields are writable, write-1-to-clear, sticky, reserved, or hardware-owned. Downstream code must use hardware-specific access rules.
- Repeated capability-list fields expose `CAP_ID`, `CAP_VER`, and `NEXT_PTR` masks but do not verify that the linked capability chain is valid for a specific ASIC instance.

## Unresolved Cross-Chunk References

- Previous chunk: needed for the opening of `BIFPLR4_COMMAND`, including its comment header, all `__SHIFT` definitions, and `IO_ACCESS_EN`/`MEM_ACCESS_EN` masks immediately preceding line 24639.
- Previous chunks: likely contain the start of the `BIFPLR4` address block and earlier `BIFPLR4_VENDOR_ID`/`BIFPLR4_DEVICE_ID` definitions, needed for a complete per-block summary.
- Next chunk: needed for the completion of `BIFPLR5_IO_BASE_LIMIT_HI` masks beginning at line 27083 and the rest of the `BIFPLR5` capability, AER, ESM, margining, and CCIX sections.
- Sibling generated headers: needed to map these masks to actual register offsets, defaults, instances, and access methods; this chunk only provides bitfield layouts.
