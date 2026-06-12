# Chunk Research: chunk_3cf2197acf5d_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 22189-24638

## Scope

This chunk is part of a generated AMD NBIO 7.7.0 register shift/mask header. It contains only preprocessor constants: no functions, structs, storage definitions, or executable statements. The constants define bit shifts and masks for PCIe/NBIO configuration registers, mostly for the `BIFPLR3` port/register block, with truncated neighboring portions of `BIFPLR2` at the beginning and `BIFPLR4` at the end.

The line window contains 2160 `#define` entries. Naming follows the generated pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the field mask.
- Comments beginning with `//BIFPLR...` name the register whose fields follow.
- `// addressBlock: nbio_pcie0_bifplr3_cfgdecp` marks the start of the `BIFPLR3` address block at line 22310.

## APIs And Exports

The exported API is a set of C preprocessor macros consumed by AMDGPU/NBIO code that reads, writes, or decodes MMIO/config-space register fields. This chunk does not define access helpers; it supplies field metadata used by helpers elsewhere, typically by combining register offsets from companion headers with these shift/mask values.

Major exported macro groups visible in this chunk:

- `BIFPLR2_ESM_LANE_*_EQUALIZATION_CNTL_20GT/25GT` and `BIFPLR2_PCIE_CCIX_TRANS_CAP`: tail of the prior BIFPLR2 block, including 20 GT/s and 25 GT/s ESM lane TX preset fields.
- `BIFPLR3_VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, revision/class/header/BIST, BAR/base/limit, bus-number, bridge-control, interrupt, vendor, subsystem, PMI, and PCIe capability fields.
- `BIFPLR3_DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_STATUS`, slot/root/device/link status 2 fields, including error-enablement, payload/read request sizing, link speed/width, ASPM, clock/power management, and hotplug-related status.
- `BIFPLR3_MSI_*`, `SSID_*`, and `MSI_MAP_*` fields for capability-list and interrupt address/map registers.
- `BIFPLR3_PCIE_VENDOR_SPECIFIC*`, VC, serial-number, AER, secondary PCIe, ACS, multicast, LTR, ARI, DPC, RP PIO, ESM, DLF, 16GT PHY, margining, and CCIX capability fields.
- Repeated per-lane groups for lanes 0-15: base PCIe equalization, 16GT equalization, margining control/status, and 20GT/25GT ESM equalization presets.
- `BIFPLR4_VENDOR_ID`, `BIFPLR4_DEVICE_ID`, and the beginning of `BIFPLR4_COMMAND`: start of the next address block, incomplete within this chunk.

No macro in this chunk invokes another macro, evaluates expressions with side effects, or depends on C type definitions.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative:

1. The chunk begins in the middle of the prior `BIFPLR2` lane-equalization series.
2. It completes BIFPLR2 25 GT/s ESM lane definitions and CCIX transaction capability.
3. It opens `nbio_pcie0_bifplr3_cfgdecp` and emits a long ordered list of `BIFPLR3` register field macros, roughly matching PCI/PCIe configuration-space capability layout followed by extended capabilities.
4. It closes the visible `BIFPLR3` material with CCIX/ESM 20 GT/s and 25 GT/s lane preset fields and `BIFPLR3_PCIE_CCIX_TRANS_CAP`.
5. It starts `nbio_pcie0_bifplr4_cfgdecp`, but the `BIFPLR4_COMMAND` group continues beyond line 24638.

Downstream control flow is external: driver code will use these constants in register read/modify/write sequences, feature discovery, link training setup, error handling, or debug/status reporting.

## State And Data Model

This header contributes no mutable software state. It models hardware register state by naming bitfields. Important state domains represented here include:

- PCI configuration identity and command/status state: vendor/device IDs, command enables, status/error bits, class/revision, BIST, BARs, bridge windows, bus numbering, and interrupt pins.
- Power management state: PMI capability, current power state, PME enable/status, data select/scale, B2/B3 and bus power support.
- PCIe link state: link capability/control/status fields, negotiated speed/width, training status, data-link active, ASPM/L0s/L1 limits, clocking, and bandwidth-management flags.
- Error state and reporting policy: AER uncorrectable/correctable status, masks, severities, ECRC capabilities/enables, root error command/source IDs, DPC status/source, RP PIO status/masks/severity/system-error/exception registers, and TLP/header/prefix log registers.
- Lane physical/link-training state: per-lane equalization presets/hints for base PCIe, 16GT, ESM 20GT, and ESM 25GT, plus per-lane margining control/status payloads.
- Extended capability state: vendor-specific, virtual channel, device serial number, ACS list header, multicast, LTR, ARI, DPC, ESM, data-link feature, 16GT PHY, PCIe margining, and CCIX/CCIX ESM.

Field masks vary between 8-bit, 16-bit, and 32-bit register views and use `L` suffixed hexadecimal constants.

## Dependencies

Direct dependencies are minimal:

- The file-level include guard and copyright/license header are outside this chunk but apply to it.
- The macro names are part of a generated register-header set and rely on companion headers for register addresses/offsets. This chunk alone defines field shifts/masks, not where registers live.
- Consumers must know whether a field is read-only, write-one-to-clear, reserved, sticky, side-effecting, or write-sensitive from hardware documentation or higher-level AMDGPU code; this header only supplies masks and offsets.
- The BIFPLR3 block appears structurally parallel to surrounding BIFPLR2 and BIFPLR4 blocks, so generated consistency across chunks matters.

## Risks

- Because these are generated hardware constants, a single wrong shift or mask can silently corrupt register programming or status interpretation. The dense repetitive lane groups make copy/generation errors hard to see in review.
- The chunk begins and ends mid-block. Any per-file merge must preserve neighboring chunks to avoid presenting incomplete `BIFPLR2` and `BIFPLR4` register coverage as complete.
- Several field groups represent error/status registers. Misusing masks for write-one-to-clear or sticky status bits in caller code can accidentally clear diagnostic state, even though the risk is not encoded in this header.
- Repeated names such as `...MASK__SHIFT` and `...MASK_MASK` in AER mask registers are generated from hardware field names and can look redundant. Consumers should not simplify names manually.
- Reserved or capability-list fields are exposed as plain masks; callers need hardware/version checks before assuming support.
- Width assumptions matter: many masks are 32-bit wide (`0xFFFFFFFFL`) while some groups are 8/16-bit views. Code that stores them in too-small integer types may truncate.

## Unresolved Cross-Chunk References

- Lines before 22189 contain the start of the `BIFPLR2` ESM lane 20GT series. This chunk starts after `BIFPLR2_ESM_LANE_8_EQUALIZATION_CNTL_20GT__...DSP...MASK`, so the complete lane-8 register group is split across chunks.
- The full BIFPLR2 address-block declaration and earlier BIFPLR2 PCIe capability context are outside this chunk.
- Lines after 24638 contain the rest of `BIFPLR4_COMMAND` and subsequent BIFPLR4 register groups. This chunk includes only the start of BIFPLR4.
- Companion address/register-offset definitions for these mask macros are outside this file or in other chunks of the generated ASIC register set.
- Any executable users that combine these masks with hardware access helpers are outside this header chunk; this report cannot determine which fields are actively used by AMDGPU paths.
