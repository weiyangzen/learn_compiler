# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h`
Chunk count: 6

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h/chunk-6c81023a77d2-00001-of-00006_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h/chunk-6c81023a77d2-00002-of-00006_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h/chunk-6c81023a77d2-00003-of-00006_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h/chunk-6c81023a77d2-00004-of-00006_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h/chunk-6c81023a77d2-00005-of-00006_research.md` |
| 6 | 1310720-1333875 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h/chunk-6c81023a77d2-00006-of-00006_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-6c81023a77d2-00001-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h`

This chunk is the opening portion of an AMDGPU ASIC register default header for NBIO 7.0. It is a generated-style C preprocessor header containing default reset/configuration values for NBIO, IOMMU, PCIe root-complex, endpoint-function, dummy PCIe, and BIFPLR configuration register blocks. It defines constants only; there are no functions, structs, enums, or executable logic visible.

Important configuration symbols are `*_DEFAULT` macros grouped by `// addressBlock:` comments. Visible groups include `cfgNB_NBCFG0_*`, `cfgIOMMU_L2_0_*`, `cfgBIF_CFG_DEV{0,1}_RC0_*`, `cfgNB_PCIEDUMMY{0,1}_0_*`, generic endpoint macros such as `cfgVENDOR_ID_DEFAULT`, many `cfgBIF_CFG_DEV{0,1}_EPF*_0_*` endpoint-function defaults, and `cfgBIFPLR{0..4}_0_*` PCIe/BIF physical-layer/root-port defaults. The include guard is `_nbio_7_0_DEFAULT_HEADER`.

The values model PCI/PCIe configuration-space defaults: vendor/device IDs, command/status, BARs, MSI/MSI-X, PCIe capability lists, link capabilities/status, AER masks/severity, lane equalization controls, ACS/ATS/PASID/ARI/LTR/SR-IOV/GPUIOV-related capability defaults, and IOMMU/SMMU ID/control defaults. Notable nonzero defaults include AMD PCI IDs such as `0x1022`, NB adapter ID `0x15d01022`, PCIe capability pointers like `0x0000a000`, MSI capability list values like `0x0000c000`, device control `0x00002810`, link capability `0x00011c03`, link capability 2 `0x0000000e`, link control 2 `0x00000003`, and repeated lane equalization defaults such as `0x00007f00`, `0x00007f0f`, or `0x00007f7f`.

Dependencies are implicit: consumers must include this header alongside matching NBIO 7.0 register address and bitfield headers. This file supplies default values, not register offsets or masks. Integration is likely through AMDGPU hardware initialization, diagnostics, register dumps, or generated register metadata paths that compare, program, or document NBIO configuration defaults.

Risks are mostly maintainability and correctness risks typical of generated hardware headers. Macro names are global and numerous, so collisions are possible, especially with generic names like `cfgVENDOR_ID_DEFAULT` and `cfgCOMMAND_DEFAULT`. Values are hardware-contract data; accidental edits can silently alter low-level PCIe/IOMMU behavior. The chunk is partial and ends mid-section at `cfgBIFPLR4_0_PCIE_MC_OVERLAY_BAR0_DEFAULT`, so later defaults and the closing include guard are not visible here.

Study notes: read the `addressBlock` comments as the primary structure. Compare blocks by device/function: many EPF and BIFPLR sections repeat the same PCIe template with small differences in interrupt defaults, capability chains, AER masks, lane equalization, and virtualization-related capabilities. Treat the macros as data generated from hardware register descriptions rather than hand-authored driver policy.

### Chunk 2: `chunk-6c81023a77d2-00002-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h`

Partial chunk of a generated AMD NBIO 7.0 register-default header. It contains only preprocessor constants of the form `*_DEFAULT`, mapping NBIO/PCIe/IOMMU/BIF register symbolic names to reset/default 32-bit values. No functions, structs, includes, guards, or active logic are visible in this chunk.

Purpose: provide canonical default values for hardware register blocks used by AMDGPU/NBIO code when comparing, initializing, documenting, or restoring ASIC register state. The visible content is grouped by `// addressBlock:` comments, which are the main structure in this fragment.

Important visible register groups include PCIe bridge/root-port config defaults for `cfgBIFPLR5_0_*` and `cfgBIFPLR6_0_*`; debug MMIO ports `mmport_[a-d]_*`; GDC, SYSHUB, SION, reset, and RAS blocks; IOMMU L2 MMIO configuration and counters; IOAPIC MMIO/index defaults; BIF root-complex config for `DEV0_RC1` and `DEV1_RC1`; PF/VF, mailbox, doorbell, scratch, BAR, GPUIOV, BACO, and reset controls; repeated RCC endpoint/downstream-port defaults; and endpoint-function PCIe config spaces for `EPF0` through the visible start of `EPF7`.

Notable defaults: many PCIe capability-list constants encode extended capability chain positions, such as `0x11000000`, `0x14000000`, `0x15000000`, `0x20020000`, `0x24000000`, `0x2a010019`, and `0x33000000`. Common PCIe link defaults recur across blocks: `LINK_CAP_DEFAULT 0x00011c03`, `LINK_CAP2_DEFAULT 0x0000000e`, `LINK_CNTL2_DEFAULT 0x00000003`, and `DEVICE_CNTL_DEFAULT 0x00002810`. Interrupt-line defaults are often `0x000000ff` for bridge/root/function blocks, while several endpoint functions use `0x00000000`. Reset-related defaults include nonzero control values such as `smnHARD_RST_CTRL_DEFAULT 0xb0000055`, `smnDEV0_PF0_FLR_RST_CTRL_DEFAULT 0x8206a0a9`, and repeated `D3HOTD0_RST_CTRL_DEFAULT 0x0000001b`.

Dependencies are implicit: these macros are useful only with companion register address and bitfield headers for NBIO 7.0. This file itself supplies values, not addresses, masks, access methods, or semantics. Consumers likely combine these names with generated `*_offset`, `*_BASE_IDX`, or bitfield definitions elsewhere in the AMDGPU register tree.

Integration role: ABI/binary-tooling relevance is high because these constants describe hardware-visible register reset state and PCIe configuration layout. Any tool that validates register dumps, decodes MMIO state, or compares firmware/driver programming against expected defaults could use this header as reference data.

Risks: the chunk is mid-file and ends mid-symbol, so it is not a complete translation unit view. The data appears generated and highly repetitive; manual edits risk silent hardware mismatches. A `0x00000000` default should not be read as “unused” without the matching register definition. Several blocks share near-identical names with only instance/function suffix changes, so copy-paste or scripted consumers must preserve the full macro name exactly. Defaults are reset values, not necessarily safe runtime write values.

Study notes: read this alongside the matching NBIO 7.0 offset and mask headers. Treat `addressBlock` comments as the map of hardware submodules. For navigation, group symbols by prefixes like `cfgBIFPLR`, `smnIOMMU_L2MMIO0`, `smnBIF_CFG_DEV0_EPF*`, `smnBIF_BX_PF0`, and `smnRCC_*`; these prefixes carry the meaningful topology.

### Chunk 3: `chunk-6c81023a77d2-00003-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h`

Partial generated-style AMDGPU NBIO 7.0 register-default header. This chunk consists almost entirely of `#define ..._DEFAULT 0x...` constants for PCIe/NBIO configuration-space and MSI-X table/PBA reset defaults. There is no executable logic, type definition, include, or conditional compilation visible here.

Important symbol families:
- `smnBIF_CFG_DEV1_EPF{0,1,2}_1_*_DEFAULT`: default PCI config and PCIe extended-capability values for NBIF device 1 endpoint functions. EPF0 includes more capabilities than EPF1/EPF2, including VC, Secondary PCIe, LTR, lane equalization, and related link registers.
- `smnPCIEMSIX_{AMDGFX,PSP,USB3_0,USB3_1,MP2,GBE0,GBE1}_PCIEMSIX_VECT{0..31}_{ADDR_LO,ADDR_HI,MSG_DATA,CONTROL}_DEFAULT`: MSI-X table entry defaults for multiple integrated functions. All visible vector fields default to `0x00000000`.
- `smnPCIEMSIX_*_PCIEMSIX_PBA_DEFAULT`: MSI-X pending-bit-array defaults, also zero.
- `smnBIFPLR{0..6}_1_*_DEFAULT`: defaults for PCIe bridge/root-port-like config blocks. Visible blocks are highly repetitive and include PCI config headers, PCIe capabilities, MSI/SSID, vendor-specific capabilities, VC, device serial number, AER, secondary PCIe, lane equalization, ACS, multicast, L1 PM substate, DPC, RP PIO, and ESM fields.
- `smnBIFP{0..3}_PCIE*_*_DEFAULT`: PCIe physical/link controller defaults for port directories, including TX/RX controls, flow-control credits, error injection/status, link training, width/speed control, equalization, L1 PM substates, strap registers, ECC, and performance counter defaults.

Notable configuration values visible:
- Many identity/header fields default to `0x00000000`, indicating this header records reset/default values rather than active device IDs.
- Common PCIe capability defaults recur: `PCIE_CAP_LIST_DEFAULT 0x0000a000`, `PCIE_CAP_DEFAULT 0x00000002`, `DEVICE_CNTL_DEFAULT 0x00002810`, `LINK_CAP_DEFAULT 0x00011c03`, `LINK_STATUS_DEFAULT 0x00000001`, `LINK_CAP2_DEFAULT 0x0000000e`, `LINK_CNTL2_DEFAULT 0x00000003`.
- AER defaults include masks/severity such as endpoint `PCIE_UNCORR_ERR_SEVERITY_DEFAULT 0x00440010`, bridge/root-port `PCIE_UNCORR_ERR_MASK_DEFAULT 0x00400000`, and bridge/root-port `PCIE_CORR_ERR_MASK_DEFAULT 0x00006000`.
- Lane equalization differs by block: endpoint EPF0 uses `0x00007f00`, while visible BIFPLR blocks use `0x00007f7f`.
- PCIe port controller defaults include link-training and link-control constants such as `PCIE_LC_TRAINING_CNTL_DEFAULT 0x94009880`, `PCIE_LC_LINK_WIDTH_CNTL_DEFAULT 0xda800006`, `PCIE_LC_SPEED_CNTL_DEFAULT 0x04400100`, and `PCIE_LC_CNTL7_DEFAULT 0x8000026e`.

Dependencies and integration role:
- This header is intended to be consumed by AMDGPU/NBIO register programming or diagnostics code that needs symbolic reset/default values for ASIC NBIO 7.0 registers.
- The `smn` prefix suggests these constants correspond to SMN-addressed register names defined elsewhere; this chunk only provides default values, not addresses or bit masks.
- The `addressBlock:` comments group macros by hardware register block and are important for mapping generated names back to hardware/IP documentation.

Risks:
- Because this is a large generated register header, manual edits are risky: one wrong hex constant can silently change hardware initialization, validation, or debug expectations.
- Repetition across EPF, MSI-X, BIFPLR, and BIFP blocks makes copy/paste mistakes hard to spot.
- The chunk begins mid-file and ends mid-define (`smnBIFP3_PCIE_LC_STATE1_DEFAULT` is cut off), so completeness, include guards, surrounding comments, and later blocks are not visible.
- Consumers must not assume zero defaults mean unused registers; many writable runtime registers naturally reset to zero but may still be significant.

Study notes:
- Read these symbols as data, not behavior: the semantic meaning comes from paired register-address and bitfield headers.
- For ABI/binary-tooling work, these constants can affect register dumps, generated decoders, default-state comparison tools, and hardware bring-up scripts.
- Useful comparison patterns are block-to-block deltas: EPF0 vs EPF1/EPF2, BIFPLR0..6 repetition, and BIFP0..3 controller defaults.
- Preserve exact macro names and values when refactoring includes or generated artifacts; downstream code likely depends on preprocessor symbol identity.

### Chunk 4: `chunk-6c81023a77d2-00004-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h`

This chunk is a generated-style AMDGPU ASIC register default header for NBIO 7.0. It contains only preprocessor constants mapping register-symbol names to 32-bit reset/default values. The visible portion covers NBIO PCIe port blocks, PCIe core registers, northbridge config/shadow/device-indirect blocks, IOMMU L1/L2/MMIO defaults, IOAPIC, RAS/PSP RAS, IOAGR, SST cores, and repeated PCIe bridge/root-port configuration defaults.

Important symbol families:

- `smnBIFP4_*`, `smnBIFP5_*`, `smnBIFP6_*`: repeated PCIe PHY/link-control defaults for BIF port instances, including TX/RX control, flow-control credits, link training, link width/speed, L1 PM substates, ECC, HPGI, and performance counters.
- `smnPCIE_*`: shared PCIe core defaults, including control/status, link-state registers, PRBS test registers, reset controls, power-gating controls, and performance counters.
- `smnNB_NBCFG1_*` / `smnNB_NBCFG2_*`: northbridge PCI config defaults, adapter IDs (`0x15d01022` visible), SMN index/data windows, scratch registers, and perf counter control.
- `smnNB_PCIE0SHADOW*`, `smnNB_NBIF1SHADOW*`, `smnSB_*`: shadow PCI bridge configuration defaults, mostly zeroed.
- `smnIOMMU_L2_*`, `smnL2_*`, `smnIOMMU_L1_*`, `mmIOMMU_MMIO_*`: IOMMU capability/control/MMIO defaults, including AMD vendor/device IDs (`0x1022`, `0x15d1`), command/event/PPR buffer base defaults, counter banks, guest address controls, SMMU ID registers, and power/clock-gating controls.
- `smnPARITY_*`, `smnRAS_*`, `smn*ACTION_CONTROL*`, `smnPSP_*`: RAS/parity/poison/syncflood/APML defaults for NBIO and PSP paths.
- `smnIOHC_*`, `smnIOAGR_*`, `smnSION_*`: IO hub glue, QoS, credit allocation, decode override, stall, and livelock watchdog defaults.
- `smnSST_CORE0_*`, `smnSST_CORE1_*`: SST core clock, enable, RSMU IDs, SION credit/timing, statistics, and backdoor defaults.
- `smnBIFPLR0_2_*` through visible `smnBIFPLR3_2_*`: PCIe bridge/root-port config-space defaults, including capability lists, PCIe device/link capability/control, MSI, AER, VC, ACS, multicast, L1 PM, DPC, RP PIO, and lane equalization defaults.

Dependencies are purely preprocessor-level: there are no includes, types, functions, or runtime code visible in this chunk. Consumers are expected to include this header and reference the macros alongside address and bitfield headers for the same ASIC block. The file’s integration role is to provide reset/default values for register programming, validation, debugging, or generated register metadata in the AMD DRM driver.

Risks and caveats:

- The chunk starts mid-definition and ends mid-block, so file guards, license text, neighboring macros, and full register coverage are not visible here.
- These constants encode hardware behavior. Incorrect edits can silently break PCIe link training, IOMMU setup, interrupt routing, reset sequencing, or RAS handling.
- Many repeated blocks differ only by instance suffix. Mechanical edits are prone to copy/paste drift, especially between `PCIE0`, `NBIF1`, `IOHC`, and `IOAGR` variants.
- Several defaults are nonzero and semantically important, such as link-control defaults, IOMMU controls, clock/power-gating controls, adapter/vendor/device IDs, interrupt pin defaults, AER masks, and SION credit allocations.
- Because these are raw hexadecimal defaults without field comments, interpretation requires the corresponding register offset and mask/shift headers; this chunk alone does not define bit meanings.

Study notes: treat this file as hardware register data, not logic. Group symbols by address-block comments first, then by prefix instance. For code navigation, pair `_DEFAULT` values with matching non-default register address macros and bitfield definitions elsewhere in the AMD ASIC register include tree. For changes, prefer regeneration from the authoritative register database if available rather than hand-editing individual constants.

### Chunk 5: `chunk-6c81023a77d2-00005-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h`

Partial header chunk defining NBIO 7.0 register reset/default values as C preprocessor macros. The visible content is almost entirely `#define ..._DEFAULT 0x...` constants for AMD GPU NBIO/PCIe/BIF configuration blocks, with comments grouping macros by generated `addressBlock`.

Important symbol families include `smnBIFPLR3_2`, `smnBIFPLR4_2`, `smnBIFPLR5_2`, and `smnBIFPLR6_2`, which describe repeated PCIe root/port configuration defaults. These blocks share many defaults: PCIe capability list `0x0000a000`, PCIe cap `0x00000002`, device control `0x00002810`, link cap `0x00011c03`, link cap2 `0x0000000e`, link control2 `0x00000003`, MSI cap list `0x0000c000`, SSID cap list `0x0000c800`, VC resource control `0x000000fe`, AER severity `0x00440010`, lane equalization `0x00007f7f`, ACS cap list `0x2f000000`, and MC cap list `0x32000000`.

The chunk also covers root-complex-style blocks `smnBIF_CFG_DEV0_RC2` and `smnBIF_CFG_DEV1_RC2`, where PCIe cap defaults are `0x00000042`, interrupt pin is `0x1`, link status is `0x00002001`, MSI message control is `0x80`, and lane equalization uses `0x00007f0f`. Endpoint function blocks such as `smnBIF_CFG_DEV0_EPF0_3`, `EPF1_2` through `EPF7_2`, and `smnBIF_CFG_DEV1_EPF0_2` through `EPF2_2` define BARs, MSI/MSI-X, PCIe extended capabilities, DPA power allocation, ACS/ATS/PASID/TPH/LTR/ARI/SR-IOV, SATA-flavored capability fields for some functions, and GPU IOV vendor-specific mailbox/framebuffer/scheduler fields. Most defaults are zero, with notable nonzero values like `DEVICE_CAP_DEFAULT 0x10000000`, `MSI_MSG_CNTL_DEFAULT 0x80`, `PCIE_BAR1_CNTL_DEFAULT 0x20`, DPA status `0x100`, SR-IOV system page size `0x1`, and lane equalization `0x00007f00`.

Later visible blocks define indirect MMIO/index-data defaults and platform-facing BIF state: `smnBIF_BX_PF1_*`, `mm*` aliases, `SYSHUB` index/data defaults, RCC endpoint/downstream controls, scratch registers, BIOS scratch registers, doorbell ranges, BACO exit timers, VDDGFX aperture ranges, HDP flush remaps, GPUIOV config sizes, and GDC doorbell/routing defaults. There are paired `smn...` and `mm...` macro namespaces for the same conceptual registers, suggesting integration with AMDGPU register access code that may use either SMN-addressed or MMIO-named symbols from generated ASIC headers.

Dependencies are implicit preprocessor consumers: driver C code and other register headers include this file for symbolic default constants. There are no functions, structs, includes, or type definitions visible in this chunk. Integration depends on exact macro spelling and values matching generated register offset/header definitions elsewhere.

Risks are mostly generated-header risks: accidental edits can silently change hardware initialization assumptions, PCIe capability exposure, interrupt/MSI behavior, power management defaults, doorbell apertures, SR-IOV/GPU-IOV configuration, or error reporting masks. The chunk starts mid-token (`S_DEFAULT`) and ends mid-definition (`#define mmPC`), so this is not a complete file view; do not infer include guards, provenance comments, or trailing macro content from this excerpt.

Study notes: read the `addressBlock` comments first, then compare repeated blocks by prefix. Nonzero defaults are the useful signal among many zero-initialized registers. Pay special attention to PCIe capability-list pointer values, AER masks/severities, lane equalization defaults, DPA power allocation ladders, BAR controls, SR-IOV/GPUIOV fields, and doorbell/HDP flush apertures because those are most likely to affect visible device behavior.

### Chunk 6: `chunk-6c81023a77d2-00006-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h`

This chunk is the trailing portion of an AMD GPU NBIO 7.0 register-default header. It consists entirely of C preprocessor constants mapping hardware register names to reset/default values, grouped by `addressBlock` comments. The visible content likely feeds AMDGPU register programming, diagnostics, or generated register metadata consumers elsewhere in the driver.

Important symbols/configuration are `*_DEFAULT` macros for PCIe endpoint/downstream blocks, RCC/BIF controls, doorbells, BACO timers, HDP flush remaps, GDC controls, MSI-X vector defaults, and SYSHUB indirect registers. Notable nonzero defaults include PCIe error control `0x00000500`, endpoint RX control `0x01000000`, downstream bus control `0x00000080`, reset enables such as `mmRCC_RESET_EN_DEFAULT 0x00008000` and `mmBX_RESET_EN_DEFAULT 0x00010003`, BACO exit timers, VDDGFX aperture ranges, doorbell aperture defaults, `mmATDMA_MISC_CNTL_DEFAULT 0x04040001`, MSI-X vector controls defaulting to `0x00000001`, and SYSHUB QoS/cacheline/control defaults.

Dependencies are implicit: this header depends on consumers knowing the corresponding register address macros and bitfield definitions from neighboring AMD ASIC register headers. The `mm` and `ix` prefixes distinguish memory-mapped/register-space style constants from indirect-indexed SYSHUB constants. There are no functions, structs, includes, or runtime logic in the visible chunk.

Its integration role is as a generated hardware-description source for the AMD DRM driver. These constants provide canonical defaults for NBIO/BIF/SYSHUB blocks and may be used to compare hardware state, initialize tables, restore registers, or document expected reset values for ASIC-specific paths.

Risks are mostly maintenance and hardware-correctness risks. A wrong hex literal can silently misconfigure low-level PCIe, doorbell, reset, power-management, coherency, or MSI-X behavior. Duplicate-looking names across address blocks, such as PCIe control defaults, require consumers to pair the macro with the correct address namespace. The first visible line appears truncated at the chunk boundary (`IE_F0_DPA_SUBSTATE_PWR_ALLOC_0_DEFAULT` without a visible `#define`), so this chunk alone should not be treated as syntactically complete. The final `#endif` shows this is the end of a guarded header, but the guard name is not visible.

Study notes: read these macros as data, not behavior. The useful structure is the address-block grouping: PCIe endpoint/downstream, RCC, BIF PF/PFVF, GDC, MSI-X, and SYSHUB. When tracing a value, search for the exact macro name in driver code and cross-reference with the matching register-address and mask/shift headers; the default value alone does not explain field semantics.
