# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h`
Chunk count: 9

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h/chunk-d9d1a93f8170-00001-of-00009_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h/chunk-d9d1a93f8170-00002-of-00009_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h/chunk-d9d1a93f8170-00003-of-00009_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h/chunk-d9d1a93f8170-00004-of-00009_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h/chunk-d9d1a93f8170-00005-of-00009_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h/chunk-d9d1a93f8170-00006-of-00009_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h/chunk-d9d1a93f8170-00007-of-00009_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h/chunk-d9d1a93f8170-00008-of-00009_research.md` |
| 9 | 2097152-2103101 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h/chunk-d9d1a93f8170-00009-of-00009_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-d9d1a93f8170-00001-of-00009`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h`

This chunk is a generated-style hardware description header for AMD BIF 5.1 registers. It defines preprocessor `*_MASK` and `*__SHIFT` constants for bitfield extraction/insertion across the BIF/PCIe block; there is no executable logic here, only ABI-relevant register layout data that other driver code will compile against.

Important symbol structure:
- Naming is uniform: `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`.
- Many registers have both direct and `_IND` forms, e.g. `MM_INDEX` vs `MM_INDEX_IND`, `BUS_CNTL` vs `BUS_CNTL_IND`; that strongly suggests mirrored direct/indirect access paths rather than separate semantics.
- Core low-level access fields appear first: `MM_INDEX`, `MM_INDEX_HI`, `MM_DATA`, `BIF_MM_INDACCESS_CNTL`.
- Major functional groups visible in this chunk:
  - Bus/config and aperture control: `BUS_CNTL`, `CONFIG_CNTL`, `CONFIG_MEMSIZE`, `CONFIG_F0_BASE`, `CONFIG_APER_SIZE`, `CONFIG_REG_APER_SIZE`.
  - Debug/interrupt/perf: `HW_DEBUG`, `BIF_DEBUG_*`, `INTERRUPT_CNTL*`, `BIF_PERFMON_*`, `PCIE_PERF_*`, PRBS/error capture registers.
  - Coherency/flush/doorbell paths: `HDP_*_FLUSH_*`, `GARLIC_FLUSH_*`, `GPU_HDP_FLUSH_*`, `GPU_GARLIC_FLUSH_*`, `BIF_DOORBELL_*`.
  - Power/reset/BACO: `BACO_*`, `BF_ANA_ISO_CNTL`, `MEM_TYPE_CNTL`, `SMU_BIF_VDDGFX_PWR_STATUS`, `BIF_RESET_*`, `BIF_MEM_PG_CNTL`, `BIF_PWDN_*`.
  - PCI config space and PCIe capability layout: standard PCI fields (`VENDOR_ID`, `COMMAND`, `STATUS`, BARs) plus capability/extended-capability fields for MSI, VC, AER, ACS, ATS, PRI/page request, PASID, TPH, MC, LTR, DPA, DSN, power budget.
  - PCIe link/PHY control and diagnostics: `PCIE_CNTL*`, `PCIE_RX_CNTL*`, `PCIE_TX_*`, `PCIE_LC_*`, `PCIEP_*`, lane equalization, speed/link-width control, strap registers.

Dependencies and integration role:
- This file depends only on the C preprocessor and its include guard; it includes no headers and declares no types/functions.
- In practice it is meant to pair with companion register-offset headers and bitfield helper code elsewhere in the driver, which will use these constants to read/write MMIO registers correctly.
- Because these values define hardware-visible layout, they are effectively part of the driver’s binary interface to this ASIC generation.

Risks and maintenance concerns:
- Extremely error-prone if used manually: callers must combine masks/shifts correctly and avoid reserved bits.
- Version skew is a real risk: these constants are ASIC-specific (`bif_5_1`), so reuse with another BIF generation could silently misprogram hardware.
- The `_IND` duplication increases the chance of mixing direct and indirect register paths.
- Many fields control reset, link training, power gating, BACO, and PCIe error behavior; misuse would have high blast radius.
- This chunk ends mid-definition at `#define BIF_RESET_EN__BIF_COR_RESET...`, so the file view is incomplete and should not be treated as exhaustive.

Study notes:
- Treat this as a register map, not “code” in the usual sense.
- Learn the block by grouping registers by subsystem rather than reading linearly: MM access, bus/config, flush/doorbell, BACO/power, PCI config/capabilities, PCIe link control.
- The `MASK`/`SHIFT` pairs are enough to reconstruct field widths and infer register purpose even without comments.
- The heavy presence of capability and link-control definitions shows this header spans both internal BIF logic and exposed PCIe configuration space.

### Chunk 2: `chunk-d9d1a93f8170-00002-of-00009`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h`

This chunk is a generated register bitfield header for AMD BIF/PCIe hardware. It does not contain executable logic; it defines `#define` constants pairing `__MASK` and `__SHIFT` values so driver code can pack/unpack MMIO or config-space register fields without hardcoding bit positions. The chunk starts mid-definition, so the full file prologue and some earlier register groups are not visible.

Important visible symbol families:
- `BIF_*`: top-level BIF reset, clock-switch, BACO, reset-control, RFE access mode, and memory power-gating fields such as `BIF_RESET_EN`, `BIF_RESET_CNTL`, `BIF_MEM_PG_CNTL`.
- `C_PCIE_P_*` and `D2F1/D2F2/D2F3_*`: indirect PCIe index/data access plus large replicated per-function/per-port register sets.
- `D2F[1-3]_PCIE_TX_*`, `RX_*`, `FC_*`, `ERR_*`: transaction-layer flow control, replay/sequence numbers, error injection, credit accounting, error handling.
- `D2F[1-3]_PCIE_LC_*`: link control/training/speed/width/equalization state, including Gen2/Gen3 straps, equalization presets, lane controls, ASPM/L0s/L1/L23 behavior.
- `D2F[1-3]_{VENDOR_ID,DEVICE_ID,COMMAND,STATUS,...}`: standard PCI/PCIe config-space layout for bridge/device headers.
- Capability and extended capability blocks: `PMI_*`, `PCIE_*`, `MSI_*`, `AER` (`PCIE_UNCORR_ERR_*`, `PCIE_CORR_ERR_*`, `PCIE_ADV_ERR_*`), `ACS_*`, `MC_*`, vendor-specific caps, VC resource caps, lane equalization controls.

Dependencies and integration role:
- These macros are intended to be consumed by AMDGPU/DRM register programming code elsewhere in the tree.
- Integration is purely ABI/hardware-contract oriented: the names encode exact register field layout for a specific ASIC BIF version (`5_1`), and higher-level code depends on these values matching silicon documentation exactly.
- The repeated `D2F1`, `D2F2`, `D2F3` blocks suggest multiple PCIe functions/ports share the same field schema with distinct register namespaces.

Risks:
- Because this is hardware-definition data, any wrong mask/shift silently misprograms registers and can cause link-training failures, power-management bugs, FLR/reset issues, or broken AER/MSI behavior.
- The file is highly repetitive; copy/paste or generation errors are hard to spot by review alone.
- Some fields control destructive or disruptive actions (`RESET`, `RETRAIN_LINK`, `SECONDARY_BUS_RESET`, error injection, ASPM/power state, completion timeout behavior), so misuse in consumer code is high-impact.
- Since the chunk is partial, register addresses and any companion helper macros are not visible here.

Study notes:
- Treat each `FOO__BAR_MASK` / `FOO__BAR__SHIFT` pair as one bitfield contract for register `FOO`.
- The most operationally important clusters in this chunk are link bring-up/training (`PCIE_LC_*`), TX/RX credit/error handling, standard PCIe capability registers, and AER/ACS/MC capability definitions.
- The repetition across `D2F1`/`D2F2`/`D2F3` is useful for diffing: if one consumer path handles one function, the same logic likely exists for sibling functions with renamed macros.
- Since there is no logic here, useful follow-up study is to locate the call sites that read/write `PCIE_LC_*`, `PCIE_ERR_*`, and reset-related fields to understand actual runtime behavior.

### Chunk 3: `chunk-d9d1a93f8170-00003-of-00009`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h`

This chunk is a large preprocessor-only register field definition block for PCIe/BIF hardware programming. It exposes `*_MASK` and `__SHIFT` constants for bit extraction/insertion, with repeated namespaces for `D2F3_*`, `D2F4_*`, and the start of `D2F5_*`. The visible content is dominated by PCIe transport, link, capability, error-reporting, MSI, ACS, multicast, and lane-equalization fields.

Important visible symbol groups:
- Link control/training/state: `D2F[3-5]_PCIE_LC_*`, including `LC_CNTL`, `LC_CNTL2/3/4/5/6`, `LC_TRAINING_CNTL`, `LC_LINK_WIDTH_CNTL`, `LC_SPEED_CNTL`, `LC_STATE0..5`, and equalization/coefficients fields.
- RX/TX/error path: `PCIE_RX_CNTL`, `PCIE_RX_CNTL3`, `PCIE_TX_CNTL`, `PCIE_ERR_CNTL`, replay/sequence/credits registers, and `PCIEP_ERROR_INJECT_*`.
- Standard PCI/PCIe config/capability space fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `PMI_*`, `PCIE_CAP*`, `DEVICE_CAP*`, `LINK_CAP*`, `SLOT_CAP*`, `ROOT_*`, `MSI_*`, `SSID_*`.
- Advanced/error/security features: `PCIE_ADV_ERR_*`, `PCIE_UNCORR_ERR_*`, `PCIE_CORR_ERR_*`, `PCIE_ACS_*`, `PCIE_MC_*`, `PCIE_VENDOR_SPECIFIC_*`.
- Hotplug/presence/debug/strap control: `PCIEP_HPGI*`, `PCIEP_STRAP_*`, `PCIEP_HW_DEBUG`, `PCIEP_PORT_CNTL`.

Dependencies and integration role:
- No functions, types, or includes are visible here; this header depends entirely on C preprocessor consumers.
- These macros are meant to be consumed by low-level register access code that reads/writes MMIO or PCIe config-space values and needs stable bit positions.
- The naming scheme implies this file is part of a register-definition layer, separating bitfield metadata from the code that actually accesses hardware.

Risks:
- Extremely high duplication across `D2F3`, `D2F4`, and `D2F5` namespaces increases maintenance risk if any field is corrected manually instead of regenerated uniformly.
- Macro-only interfaces provide no type safety; mixing masks/shifts from the wrong register block or prefix would compile cleanly.
- This chunk starts and ends mid-definition, so it is not sufficient on its own to validate completeness or syntax of the whole header.
- Reserved-field macros are exposed alongside active fields; callers can accidentally program reserved bits unless masked carefully.

Study notes:
- Treat each pair `FOO_MASK` + `FOO__SHIFT` as the canonical encoding contract for a single bitfield.
- The `LC_*` families are the most integration-critical in this chunk: they cover link state machine behavior, speed change, width negotiation, equalization, and power-management transitions.
- The `PCIE_*CAP*`, `*_CNTL*`, and `*_STATUS*` groups mirror PCIe capability structures closely, so cross-referencing with PCIe spec terminology is likely the fastest way to understand intent.
- Because only masks/shifts are present, meaningful behavior has to be reconstructed from the consumer code that applies these macros.

### Chunk 4: `chunk-d9d1a93f8170-00004-of-00009`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h` (chunk `chunk-d9d1a93f8170-00004-of-00009`)

This chunk is a pure macro table for PCIe/BIF register bitfields: each field is emitted as paired `..._MASK` and `...__SHIFT` constants, with no functions, types, or logic. It appears to cover several replicated register banks, notably `D2F5_*`, `D3F1_*`, and `D3F2_*`, and the chunk starts and ends mid-stream, so it is only a partial view of the header.

Important visible symbol families:
- Link-control and training registers: `PCIE_LC_CNTL[2-6]`, `PCIE_LC_TRAINING_CNTL`, `PCIE_LC_LINK_WIDTH_CNTL`, `PCIE_LC_SPEED_CNTL`, `PCIE_LC_N_FTS_CNTL`, `PCIE_LC_STATE[0-5]`.
- PCI/PCIe config-space style fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, bridge window registers, MSI, SSID, PMI, PCIe capability, slot/root/device/link capability and status registers.
- Advanced/error features: `PCIE_ADV_ERR_*`, `PCIE_UNCORR_ERR_*`, `PCIE_CORR_ERR_*`, `PCIE_ERR_SRC_ID`, `PCIEP_ERROR_INJECT_*`.
- Lane/equalization and PHY tuning: `PCIE_LANE_*_EQUALIZATION_CNTL`, `PCIE_LANE_ERROR_STATUS`, `PCIE_LC_FORCE_COEFF`, `PCIE_LC_BEST_EQ_SETTINGS`.
- Flow-control / transport internals in `D3F1_*` and `D3F2_*`: `PCIE_TX_*`, `PCIE_RX_*`, credits, replay, sequence, requester ID, vendor-specific transport state.

Dependencies and integration role:
- This header is data-only and depends on external register-access code to read/write MMIO or indexed PCIe port registers.
- It is meant to be paired with matching register address definitions elsewhere; this file only tells callers how to isolate or program individual bitfields once the correct register word is in hand.
- Because the symbols encode hardware register layout directly, they are part of the driver’s hardware-facing contract and are ABI-relevant at the silicon interface level.

Risks:
- The file offers no type safety or helper APIs; callers must apply masks/shifts correctly and preserve unrelated bits.
- Repeated banks (`D2F5_*`, `D3F1_*`, `D3F2_*`) have near-identical field names, so using the wrong namespace against the wrong function/register block is an easy integration bug.
- Many fields are clearly control or status bits for training, equalization, link width/speed renegotiation, AER, and hotplug; incorrect writes can destabilize PCIe link bring-up or error handling.
- Reserved fields are present throughout; software must avoid inventing values for them.
- This chunk is incomplete: it starts mid-definition and ends truncated at `D3F2_PCIE_LC_SP...`, so any study or tooling built from this excerpt alone is necessarily partial.

Study notes:
- Naming convention is consistent: `REGISTER__FIELD_MASK` gives the bit mask, `REGISTER__FIELD__SHIFT` gives the LSB position.
- The chunk is best read by register family rather than linearly. A practical order is:
  1. `PCIE_LC_*` for link state machine behavior.
  2. PCIe capability / status families for standards-facing configuration.
  3. AER / ACS / VC / multicast capability groups.
  4. `TX_*` / `RX_*` / credit registers for transport internals.
- The large amount of repetition strongly suggests generated register metadata rather than handwritten source; edits here would be high-risk unless the generation source is known.

### Chunk 5: `chunk-d9d1a93f8170-00005-of-00009`

### `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h` (chunk notes)

This chunk is a pure register bitfield-definition header: a dense set of `#define` macros giving `*_MASK` and `*__SHIFT` values for PCIe/BIF registers. The visible slice covers mostly `D3F2_*`, `D3F3_*`, and `D3F4_*` namespaces, suggesting repeated register layouts for multiple PCIe device/functions or logical functions within the BIF block. The chunk begins mid-definition, so it is only a partial view.

Important symbol families visible here:
- Link/speed control: `PCIE_LC_SPEED_CNTL`, `PCIE_LC_CNTL*`, `PCIE_LC_LINK_WIDTH_CNTL`, `PCIE_LC_TRAINING_CNTL`, `PCIE_LC_BW_CHANGE_CNTL`.
- Equalization/tuning: `PCIE_LC_FORCE_COEFF`, `PCIE_LC_BEST_EQ_SETTINGS`, `PCIE_LC_FORCE_EQ_REQ_COEFF`, `PCIE_LANE_*_EQUALIZATION_CNTL`, `PCIE_LC_CDR_CNTL`.
- PCI/PCIe config-space capability layout: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `PMI_*`, `PCIE_*`, `MSI_*`, `SSID_*`, `ACS_*`, `MC_*`, AER-related `PCIE_UNCORR_ERR_*`, `PCIE_CORR_ERR_*`, `PCIE_ADV_ERR_*`.
- Port/flow-control/debug: `PCIEP_PORT_CNTL`, `PCIE_TX_*`, `PCIE_RX_*`, credits/FC registers, `PCIEP_ERROR_INJECT_*`, `PCIEP_HW_DEBUG`.

Dependencies and integration role:
- This header is data-only; it does not define register addresses, types, or access helpers.
- Driver code elsewhere will combine these masks/shifts with raw register reads/writes to pack and unpack hardware fields.
- The repeated namespace structure makes it a low-level ABI surface between the AMD DRM driver and the hardware register layout.

Risks:
- High copy/paste/autogen sensitivity: the `D3F2`/`D3F3`/`D3F4` blocks are nearly identical, so any manual edit risks desynchronizing functions.
- Because fields are split into separate `MASK` and `SHIFT` macros, callers must apply them consistently; misuse silently corrupts register programming.
- Some macros expose destructive/debug behavior (`RESET_LINK`, `ERROR_INJECT_*`, `GO_TO_RECOVERY`, `FORCE_*`), so incorrect writes can destabilize link training or error handling.
- The chunk truncates at `D3F4_STATUS__FAST_BACK_CAP...`, confirming this is not a complete logical section.

Study notes:
- Treat this file as a hardware schema, not logic.
- Start from the higher-signal groups: link bring-up (`LC_*`), standard PCIe capability blocks, then AER/equalization/error injection.
- When tracing runtime behavior, pair the field names with the driver code that reads/writes them; the macro names are descriptive enough to map directly to PCIe concepts like ASPM, equalization, hotplug, MSI, ACS, and AER.
- The lane equalization macros (`LANE_0`..`LANE_15`) show explicit x16-width support in the visible slice.

### Chunk 6: `chunk-d9d1a93f8170-00006-of-00009`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h` (chunk view)

**Purpose**  
This chunk is a register bitfield definition header: it maps PCIe/BIF register fields to `*_MASK` and `*_SHIFT` macros for AMD GPU BIF/bridge hardware. The content is data-only, with no functions or structs visible. It is ABI-relevant because driver code will use these constants to encode/decode MMIO or PCI configuration register values exactly.

**Important symbols and visible structure**  
The chunk is dominated by macro families keyed by hardware block / function prefix:

- `D3F4_*` and `D3F5_*`: PCI/PCIe config-space style fields for device/function instances, including:
  - standard config header fields like `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`
  - bridge fields like `SUB_BUS_NUMBER_LATENCY`, `IO_BASE_LIMIT`, `MEM_BASE_LIMIT`, `PREF_BASE_LIMIT`
  - PCIe capability blocks like `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `LINK_CAP`, `LINK_CNTL`, `SLOT_CAP`
  - extended capabilities such as AER (`PCIE_UNCORR_ERR_*`, `PCIE_CORR_ERR_*`, `PCIE_ADV_ERR_CAP_CNTL`), ACS, VC, MC, device serial number, MSI, MSI mapping
  - lane equalization/training registers (`PCIE_LANE_*_EQUALIZATION_CNTL`, `LINK_CNTL2/3`, `LINK_STATUS2`)
- `D3F5_PCIEP_*`, `D3F5_PCIE_TX_*`, `D3F5_PCIE_RX_*`, `D3F5_PCIE_LC_*`: deeper port/core control for transmit, receive, credits, replay, error injection, link control, speed control, equalization, and link training state.
- `PSX80_WRP_*` and later `PSX81_WRP_*`: wrapper/strap registers for platform variants or instances, exposing boot-time or fuse-like configuration knobs for AER, ACS, ARI, LTR, OBFF, equalization presets, ASPM, speed limits, hotplug behavior, and diagnostics.
- `C_PCIE_INDEX` / `C_PCIE_DATA`: generic full-register access macros, likely for indirect indexed access.

The consistent `FIELD__NAME_MASK` + `FIELD__NAME__SHIFT` pattern strongly suggests autogenerated hardware headers.

**Dependencies and integration role**  
Visible dependencies are naming- and usage-level rather than `#include`-level:

- These macros are consumed by low-level AMD DRM/BIF code that reads/writes registers and needs stable bit layouts.
- The PCIe capability and AER/ACS/MSI definitions integrate with link training, error handling, hotplug, power management, and virtualization/isolation features.
- Wrapper strap macros integrate firmware/strap defaults with runtime link policy, especially around Gen2/Gen3 enablement, equalization behavior, payload sizes, and error policy.

Because this file contains only constants, correctness depends entirely on external code using the right prefix/register family and honoring reserved bits.

**Risks and maintenance concerns**  
- No type safety: mixing `D3F4_*`, `D3F5_*`, `PSX80_*`, and `PSX81_*` fields would compile cleanly but program the wrong register layout.
- Reserved-field risk is high; many macros explicitly expose `RESERVED` masks, so callers must preserve/avoid those bits.
- The file is extremely repetitive, which is typical for generated headers but makes manual review difficult and copy/paste mistakes hard to spot.
- This chunk starts and ends mid-stream, so any local conclusions should be limited to the visible macro families only.
- Variant duplication (`PSX80` vs `PSX81`, multiple port suffixes `A`..`E`) suggests port/instance-specific configuration that can be easy to misaddress.

**Study notes**  
- Read by prefix family, not linearly: `D3F4/D3F5` for config/capability space, `PCIEP/TX/RX/LC` for live link logic, `PSX8x_WRP` for wrapper straps and platform defaults.
- For link bring-up/debug, the most relevant visible groups are `LINK_*`, `LINK_CNTL2/3`, `LANE_*_EQUALIZATION_CNTL`, `LC_*`, `TX_*`, `RX_*`, and AER error registers.
- For feature enablement, the strap macros are the policy layer; the `D3F*` capability/control macros are the exposed PCIe register layer.

### Chunk 7: `chunk-d9d1a93f8170-00007-of-00009`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h`

This chunk is a macro-only slice of an AMD BIF/PCIe register-field mask header for the `bif_5_1` block. It defines `#define` pairs of `*_MASK` and `*__SHIFT` constants for bitfield extraction/packing, covering wrapper (`WRP`), BIF PCIe core, reset/power control, performance counters, and PHY lane/common control. The visible content is data-definition infrastructure, not executable logic.

Important symbol groups visible in this chunk:
- `PSX81_WRP_BIF_STRAP_*`, `PSX81_WRP_PCIE_*`, `PSX81_WRP_LNCNT_*`, `PSX81_WRP_DTM_*`, `PSX81_WRP_DELAYLINE_*`: wrapper-level strap/configuration fields for link speed, ASPM, EQ, hot-plug, hold-training, lane counters, deterministic timing, and delay-line control/status.
- `RFE_*`: reset/power/warm-reset/timeout/arbitration control fields for what appears to be a wrapper/front-end reset engine.
- `PSX80_BIF_PCIE_*` and `PSX81_BIF_PCIE_*`: large mirrored PCIe core field sets for two ASIC variants, including control/status, config, debug, PRBS, software reset, clock/power management, loopback, lane muxing, and link-management power controls.
- `PSX80_PHY0_COM_COMMON_*`, `PSX80_PHY0_RX_*`, `PSX80_PHY0_TX_*`: PHY common and per-lane RX/TX controls, fuses, equalization/adaptation, PRBS/debug, electrical idle detection, DLL/CDR tuning, and broadcast-vs-per-lane programming fields.

Dependencies and integration role:
- This header depends on companion code using these constants with MMIO register reads/writes; by itself it only supplies field metadata.
- It is meant to pair with register address headers for the same IP block so driver code can isolate or set individual hardware fields.
- The duplicated `PSX80_*` and `PSX81_*` namespaces show that consumers must select the correct ASIC-family symbol set at compile time or in ASIC-specific code paths.
- Broadcast vs lane-specific PHY macros indicate integration with low-level training/calibration code that can configure all lanes at once or override individual lanes.

Risks and sharp edges:
- The file is extremely repetitive; the main maintenance risk is choosing the wrong prefix (`PSX80` vs `PSX81`, wrapper vs core vs PHY, broadcast vs per-lane).
- All semantics are encoded only in names; there are no typed helpers here, so callers must apply masks/shifts correctly and preserve unrelated bits manually.
- Many fields control resets, power gating, PRBS/test modes, training bypass, and PHY overrides; misuse in driver code can destabilize bring-up or recovery paths.
- The chunk begins mid-token and ends mid-definition, so this partial view should not be treated as a complete inventory of the header.

Study notes:
- Read this header by prefix, not linearly: `WRP_`, `RFE_`, `BIF_PCIE_`, `LM_`, `PHY0_COM_COMMON_`, `PHY0_RX_`, `PHY0_TX_`.
- Treat each `*_MASK`/`*_SHIFT` pair as one logical field descriptor.
- The `STRAP_*` groups describe default capability/config bits; `SWRST_*` groups describe reset sequencing controls; `PERF_*` groups expose performance-counter muxing; `PRBS_*` and `DFX/DEBUG` groups are diagnostic/test plumbing.
- The PHY section is the most behaviorally dense part of this chunk: it exposes calibration/adaptation knobs, per-lane power state, equalization/FOM controls, and explicit bypass paths that low-level link training code would rely on.

### Chunk 8: `chunk-d9d1a93f8170-00008-of-00009`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h`

This chunk is a generated register-field mask/shift header for AMD BIF/PHY blocks. Its purpose is to give driver code compile-time constants for packing/unpacking MMIO register bitfields, not to implement logic directly. The visible slice is dominated by `PSX80_*` and `PSX81_*` families, suggesting ASIC-generation-specific layouts within the BIF 5.1 register map.

Important symbol groups in this chunk:
- `*_MASK` / `*__SHIFT` pairs are the core ABI surface; callers combine them with register values to read/write fields safely.
- PHY TX tuning/debug fields: `PSX80/81_PHY0_TX_DFX_*`, `TX_DEEMPH_*`, `TX_TSTMARGDEEMPH_*`, `TX_MARGDEEMPHSTATUS_*`, `TX_TXCNTRL_*`.
- PHY RX/common adaptation and debug fields: `PSX81_PHY0_COM_COMMON_*`, `RX_CMD_BUS_*`, `RX_RX_CTL_*`, `RX_DLL_CTL_*`, `RX_RXTEST_REGS_*`, `RX_ELECIDLE_DEBUG_*`, `RX_ADAPTCTL_*`, `RX_FOMCALCCTL_*`, `RX_ADAPT_CFG_BYP_EN_*`, `RX_DBG_BYP_EN_*`, `RX_ADAPTDBG1_*`.
- PLL control/status fields: `HTPLL_ROPLL_*` and `LCPLL_LCPLL_*` expose power-down, calibration, lock detect, frequency mode, measurement, and fuse-derived tuning controls.
- PIF-level power/control/status fields: `PSX80/81_PIF0_CTRL`, `TX_CTRL`, `RX_CTRL`, `GLB_OVRD`, `CMD_BUS_*`, `LANE*_OVRD*`, `BIF_CMD_STATUS`, `STRAP_0`, `SCRATCH`, `HW_DEBUG`.

Dependencies and integration role:
- This header depends on matching register-address headers elsewhere in the AMDGPU tree; by itself it only names field encodings.
- It is meant for low-level BIF/PCIe/PHY programming paths in the DRM AMD driver, especially link bring-up, power-state transitions, lane overrides, TX/RX equalization, PLL management, and PHY diagnostics.
- Broadcast vs per-lane duplication (`*_BROADCAST` and `*_LANE0..7`) indicates integration with code that can either program all lanes together or target one lane.

Risks visible from the chunk:
- The file is highly repetitive and likely machine-generated; manual edits would be error-prone and could silently break hardware programming.
- There are many near-identical PSX80 vs PSX81 definitions; using the wrong family would misprogram fields even when names look similar.
- Broadcast and per-lane fields share semantics but not always identical placement across blocks, so helper code must not overgeneralize.
- This is a partial chunk: the leading `X_LANE1__obs_en_MASK 0x1` and trailing truncated `#defi` show chunk-boundary damage, so syntax validity of the full file cannot be judged from this excerpt alone.

Study notes:
- Read this as a data table, not handwritten code. Group symbols by hardware block first: TX PHY, RX PHY, PLLs, then PIF wrapper.
- For reverse-tracing behavior, start from higher-level driver code that writes BIF/PHY registers, then map each field name here to the corresponding register offset from the companion address header.
- The `OVRD`, `BYP`, `DBG`, `TEST`, and `STATUS` suffixes are especially important for bring-up and lab/debug paths; `CTRL`, `PWR`, `FREQMODE`, and `DEEMPH` are likely on normal runtime paths.

### Chunk 9: `chunk-d9d1a93f8170-00009-of-00009`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h`

This chunk is the tail of a register bitfield mask header. It defines preprocessor constants for `PSX81_PIF0_LANE6_*` and `PSX81_PIF0_LANE7_*` override registers, then closes the include guard with `#endif /* BIF_5_1_SH_MASK_H */`. The visible content is data-only: no functions, structs, or executable logic.

Important symbols follow a strict pattern:
- `*_OVRD__..._MASK` and `*_OVRD__...__SHIFT` describe enable/override-control bits for lane 7, plus the end of lane 6.
- `*_OVRD2__..._MASK` and `*_OVRD2__...__SHIFT` describe the corresponding value fields.
- Repeated fields include `GANGMODE`, `FREQDIV`, `LINKSPEED`, `TWOSYMENABLE`, `TXPWR`, `TXPGENABLE`, `RXPWR`, `RXPGENABLE`, `ELECIDLEDETEN`, `ENABLEFOM`, `REQUESTFOM`, `RESPONSEMODE`, `REQUESTTRK`, `REQUESTTRN`, `COEFFICIENTID`, `COEFFICIENT`, and `CDREN`.
- Lane scoping is encoded in the suffixes `_6` and `_7`, so each lane gets its own macro set.

Dependencies and integration role are purely preprocessor-level in this excerpt: other low-level AMD GPU code can combine these `MASK`/`SHIFT` constants when packing or unpacking hardware register values. The naming implies paired usage where `*_OVRD` gates whether a field is overridden and `*_OVRD2` supplies the actual programmed value.

Risks in this style are straightforward:
- No type safety or helper macros are visible, so callers must shift and mask correctly.
- The duplicated per-lane namespace is easy to misuse via copy/paste errors across lanes.
- Because this is only a tail chunk, register addresses, surrounding lane definitions, and any higher-level composition helpers are not visible here.

Study notes:
- Treat this as generated or schema-like hardware interface data rather than handwritten logic.
- The consistent `MASK` + `SHIFT` pairing is the key pattern to recognize.
- The chunk begins mid-line and ends at the file terminator, so it is best read as a partial catalog of lane override fields rather than a complete file overview.
