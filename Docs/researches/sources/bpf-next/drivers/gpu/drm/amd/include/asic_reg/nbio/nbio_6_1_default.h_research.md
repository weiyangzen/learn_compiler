# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`
Chunk count: 8

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h/chunk-dbc3a4215c83-00001-of-00008_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h/chunk-dbc3a4215c83-00002-of-00008_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h/chunk-dbc3a4215c83-00003-of-00008_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h/chunk-dbc3a4215c83-00004-of-00008_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h/chunk-dbc3a4215c83-00005-of-00008_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h/chunk-dbc3a4215c83-00006-of-00008_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h/chunk-dbc3a4215c83-00007-of-00008_research.md` |
| 8 | 1835008-2054629 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h/chunk-dbc3a4215c83-00008-of-00008_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-dbc3a4215c83-00001-of-00008`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`

This is a generated-style AMDGPU ASIC register default-value header for NBIO 6.1. The visible chunk contains only preprocessor constants: no functions, structs, enums, includes, or executable logic. It is guarded by `_nbio_6_1_DEFAULT_HEADER` and licensed under the MIT-style AMD permission notice.

Purpose: provide reset/default values for NBIO, NBIF/BIF, PCIe config-space, RCC, GDC, SYSHUB, SION, reset, RAS, doorbell, MSI/MSI-X, SR-IOV/GPU IOV, and related register blocks. Constants follow the pattern:

```c
#define <register_name>_DEFAULT 0x........
```

Important symbol families:
- `cfgPSWUSCFG0_*_DEFAULT`: upstream switch/PCIe config defaults, including PCIe capability, link, MSI, VC, AER, ACS, LTR, ARI, L1 PM, and ESM fields.
- `cfgBIF_CFG_DEV0_EPF{0,1}_0_*_DEFAULT`: endpoint physical function defaults for device 0, functions 0 and 1. Includes BARs, MSI/MSI-X, AER, BAR enhanced capability, DPA, ATS, PASID, PRI, TPH, SR-IOV, and GPUIOV vendor-specific fields.
- `cfgBIF_CFG_DEV0_SWDS0_*_DEFAULT` and `smnBIF_CFG_DEV0_SWDS1_*_DEFAULT`: downstream switch/device config defaults, with bridge-like fields and PCIe lane/equalization defaults.
- `cfgBIF_CFG_DEV0_EPF0_VF0..VF15_0_*_DEFAULT`: virtual-function config defaults. These are highly repetitive and include base PCI config, PCIe capability, MSI/MSI-X, vendor-specific, AER, ATS, and ARI defaults.
- `mm*` constants: MMIO-style defaults for indexed access, BIOS scratch, interrupt control, RCC, BIF, doorbells, BACO timers, VDDGFX ranges, mailbox, GDC, and MSI-X vectors.
- `smn*` constants: SMN-addressed equivalents for GDC, SYSHUB, SION, reset/RAS, shadow config, RCC endpoint/downstream, and PF-specific BIF blocks.

Dependencies are implicit: this header is meant to be paired with address and bitfield headers for NBIO 6.1. By itself it does not define register offsets or masks; it only supplies default literal values. Consumers likely include it when comparing, initializing, or documenting hardware register state, but the visible chunk does not show any caller.

Integration role: this file is ABI/binary-tooling relevant because the constants encode hardware-visible reset/config values. Many defaults describe PCIe capability layout and device behavior, such as `*_PCIE_CAP_LIST_DEFAULT`, `*_LINK_CAP_DEFAULT`, `*_MSI_MSG_CNTL_DEFAULT`, `*_PCIE_ADV_ERR_RPT_ENH_CAP_LIST_DEFAULT`, `*_PCIE_SRIOV_*_DEFAULT`, doorbell aperture defaults, and reset control defaults. Any tooling that decodes AMDGPU register dumps may rely on these names and values staying aligned with the corresponding ASIC register map.

Risks:
- The file is mechanically repetitive; copy/paste or generator errors would be hard to spot manually, especially across `EPF0`, `EPF1`, and `VF0..VF15`.
- Several symbols share similar semantic names under different prefixes (`cfg`, `mm`, `smn`), so consumers must use the matching address space/register namespace.
- Most defaults are `0x00000000`, which makes nonzero values especially significant; accidental zeroing of values like `0x00002810`, `0x00011c03`, `0x00000080`, `0x00440010`, `0x30000000`, or doorbell/VDDGFX aperture values could alter hardware interpretation.
- The provided chunk ends mid-definition at `smnRCC_DWN_DEV0_1_DN_PCIE_BUS_CNTL_DEFAULT`, so this is only a partial view of the file.

Study notes: read this alongside the matching NBIO 6.1 offset and shift/mask headers. Treat names as structured metadata: prefix identifies address access family, middle identifies hardware block/function/VF, and suffix identifies the register. Focus on nonzero defaults first, because they encode actual enabled capability bits, timer defaults, aperture ranges, reset defaults, and PCIe capability list placement.

### Chunk 2: `chunk-dbc3a4215c83-00002-of-00008`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`

This chunk is a generated-style AMD GPU NBIO 6.1 register default header. It contains only C preprocessor constants of the form `#define smn..._DEFAULT 0x...`, grouped by `// addressBlock:` comments. The visible portion starts mid-file and ends mid-line, so header guards, includes, provenance comments, and later constants are not visible here.

Purpose: provide reset/default values for NBIO/NBIF/PCIe/PHY-related SMN registers used by AMDGPU low-level register programming, diagnostics, or generated register tables. There are no functions, structs, enums, or executable logic in this chunk.

Important symbol groups:
- RCC/downstream and strap defaults: `smnRCC_DWNP_DEV0_1_*_DEFAULT`, `smnRCC_STRAP2_RCC_DEV0_EPF0_STRAP0_DEFAULT`.
- NBIF/BIF misc and reset defaults: `smnBIFC_*`, `smnNBIF_*`, `smnHARD_RST_CTRL_DEFAULT`, `smnDEV0_PF*_FLR_RST_CTRL_DEFAULT`, interrupt status/mask defaults, D-state reset defaults.
- PCI config-space defaults for physical functions: large repeated blocks for `smnBIF_CFG_DEV0_EPF0_1_*_DEFAULT` and `smnBIF_CFG_DEV0_EPF1_1_*_DEFAULT`.
- PCI config-space defaults for virtual functions: repeated blocks for `smnBIF_CFG_DEV0_EPF0_VF0_1_*_DEFAULT` through visible `VF15`, covering vendor/device IDs, BARs, MSI/MSI-X, PCIe capabilities, AER, ATS/ARI, and SR-IOV-related defaults.
- MSI-X table/PBA defaults: `smnPCIEMSIX_VECT0_*_DEFAULT` through `smnPCIEMSIX_VECT31_*_DEFAULT`, plus `smnPCIEMSIX_PBA_DEFAULT`.
- PCIe link/controller defaults: `smnPCIEP_*`, `smnPCIE_TX_*`, `smnPCIE_RX_*`, `smnPCIE_LC_*`, `smnSWRST_*`, `smnRSMU_*`, performance counter and PRBS defaults.
- Synopsys/DWC PHY defaults: `smnDWC_E12MP_PHY_X4_NS_X4_0_*`, including PLL, spread-spectrum, lane TX/RX power, CDR, adaptation, slicer, analog override, and status defaults for lanes 0-3; lane 3 begins at the end of the chunk and is incomplete.

Dependencies are purely textual: consumers must include this header and refer to macro names exactly. The constants depend on the corresponding address/register-name header existing elsewhere, but that address mapping is not visible in this chunk.

Integration role: this file is part of the AMDGPU ASIC register description layer. It likely pairs register symbolic names with their hardware reset values for NBIO 6.1 bring-up, save/restore, validation, or generated debug dumps. The repeated PF/VF blocks indicate support for SR-IOV-style PCIe function layouts even when many defaults are zero.

Risks:
- These values are hardware-contract data; changing a literal without matching ASIC documentation can break PCIe link training, reset behavior, interrupt masking, VF exposure, or PHY calibration.
- Many capability-list defaults encode PCIe capability offsets/IDs in packed bitfields, so they are easy to misread as simple scalar values.
- Repetition across PFs/VFs makes copy-paste drift plausible; automated generation or diffing against vendor specs is safer than manual edits.
- The chunk begins and ends inside the file, so completeness cannot be assessed from this view.

Study notes: read addressBlock comments as the main structure. Treat macro prefixes as hierarchy: `BIF_CFG_DEV0_EPF0` is PF0 config space, `EPF0_VF<N>` is VF config space, `PCIEMSIX` is MSI-X storage, `PCIE_LC` is link control, and `DWC_E12MP_PHY...LANE<N>` is per-lane PHY configuration. Most zero defaults mean disabled/uninitialized/reset state; nonzero constants are the ones worth cross-checking against register bitfield definitions.

### Chunk 3: `chunk-dbc3a4215c83-00003-of-00008`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`

This chunk is a generated-style AMD GPU NBIO ASIC register-default header. It contains only C preprocessor `#define` constants mapping register-symbol names to reset/default hexadecimal values for NBIO 6.1, specifically around `DWC_E12MP_PHY_X4_NS_X4_0` PHY blocks. There are no functions, structs, includes, or executable logic visible.

Important symbol families include per-lane PHY defaults for `LANE3`, generic `LANEX`, and raw lanes `RAWLANE0` through `RAWLANE3`. These cover PCS/PMA override inputs and outputs, FSM status/fast-calibration controls, AON adaptation state, IRQ control defaults, TX/RX control defaults, RX CDR/DPLL/adaptation/statistics defaults, analog override/status defaults, and power-state/power-up timing registers. The chunk also defines common/supervisor blocks such as `RAWCMN_DIG_MEM_CMN2` through `CMN6`, `SUPX_DIG_*`, `SUPX_ANA_*`, MPLL A/B power/SSC defaults, and RTUNE defaults.

The visible dependency model is purely preprocessor-based: downstream C code can include this header and refer to constants such as `smnDWC_E12MP_PHY_X4_NS_X4_0_RAWLANE0_DIG_TX_CTL_TX_FSM_CTL_DEFAULT` or `smnDWC_E12MP_PHY_X4_NS_X4_0_SUPX_DIG_IDCODE_LO_DEFAULT`. The `smn` prefix suggests these are SMN-addressed register names, but this chunk only provides default values, not addresses or bit fields.

Integration role is hardware bring-up/configuration support for the AMD DRM driver stack. These constants likely pair with sibling register-address and mask/shift headers so driver code or generated tables can compare hardware reset values, initialize PHY state, program workarounds, or document ASIC defaults. The repeated `RAWCMN*` memory-bank entries look like firmware-like microprogram/default memory contents encoded as register defaults, making exact values ABI/hardware-contract relevant.

Risks are mostly maintainability and correctness risks inherent to generated register headers. A single mistyped hex literal can silently alter PHY tuning, power timing, link training, PLL setup, or interrupt/reset behavior. The chunk begins mid-value (`x000003e8`) and ends mid-symbol, so this partial view cannot confirm header guards, provenance comments, complete macro set, or whether adjacent chunks contain matching address definitions. The heavy repetition across lanes makes manual edits especially error-prone; differences between `LANE3`, `LANEX`, and `RAWLANE*` should be assumed intentional unless checked against the generator/source specification.

Study notes: treat this file as data, not logic. Useful reading anchors are the naming hierarchy: `RAWLANE*` for per-physical-lane digital/PCS/PMA/AON/IRQ controls, `LANEX` for lane-template defaults, `SUPX` for supervisor/common PLL and analog controls, and `RAWCMN_DIG_MEM_CMN*` for common memory banks. Values like `0x00000080`, `0x00000800`, `0x0000ffff`, and `0x00000000` recur heavily and likely represent neutral offsets, masks, or disabled/default states, but their bit meanings are not visible in this chunk.

### Chunk 4: `chunk-dbc3a4215c83-00004-of-00008`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`

This chunk is a partial view of a large AMDGPU NBIO 6.1 register-default header. It consists almost entirely of C preprocessor constants named `*_DEFAULT`, mapping hardware register/default-state symbols to fixed hexadecimal values. There is no executable logic, type definition, include directive, or build rule visible in this chunk.

Purpose: provide default reset/programming values for NBIO/DXIO/PCIe PHY and PCS-related registers, especially Synopsys/DWC `E12MP_PHY_X4_NS` blocks, PCS lane groups, KPFIFO, KPNP, and PCIe x16 PCS control blocks. The constants are likely consumed by AMDGPU register programming, debug, or generated register-table code elsewhere, but this chunk itself only exposes the default-value macros.

Important visible symbol groups include:

- `smnDWC_E12MP_PHY_X4_NS_X4_0_*_DEFAULT`: defaults for PHY instance `X4_0`, including `RAWCMNX_DIG_MEM_CMN4/5/6`, raw lane PCS/PMA/FSM/AON/IRQ/TX/RX controls.
- `smnDXIO_*_DEFAULT`, `smnPCS_*_DEFAULT`, `smnMAC_CAPABILITIES*_DEFAULT`: DXIO/PCS linkage, lane-group mapping, aperture, reset, and capability defaults.
- `smnKPFIFO0_*_DEFAULT`: KPFIFO0 transmit FIFO and PCS/PMA reset defaults.
- `smnKPNP_SNPS0_*_DEFAULT`: KPNP hardware/version, PHY/lane request/status, PMA controls, and reset defaults.
- `smnPCS_PCIEX16_*_DEFAULT`: PCIe x16 global controls and per-lane controls `LANE0` through `LANE15`.
- `smnPCS_LANE*_CNTRL1_DEFAULT` and `smnPCS_LANE*_COEFF{1,2,3}_DEFAULT`: repeated per-lane PCIe coefficient defaults, identical across lanes in this chunk.
- `smnDWC_E12MP_PHY_X4_NS_X4_1_*_DEFAULT`: a second PHY instance `X4_1`, with SUP, LANE0-LANE3, RAWCMN, and RAWCMNX memory defaults mirroring much of the `X4_0` structure.

Dependencies are purely preprocessor-level: consumers must include this header and use the macro names directly. The `smn` prefix suggests these correspond to SMN-addressed AMD registers, but this chunk only shows default values, not addresses or bitfield masks. The address-block comments partition the constants by hardware register block and are important for navigation.

Integration role: this file is ABI/binary-tooling-relevant in the hardware sense rather than userspace ABI. Any consumer relying on these constants will program or compare low-level GPU/NBIO register state. Values such as PLL/SSC controls, PHY power timing, CDR/adaptation configuration, reset defaults, PCIe lane numbering, and coefficient tables are sensitive hardware configuration data.

Risks:

- Manual edits are high risk. A one-bit change in these defaults can alter PCIe/PHY bring-up, lane training, reset behavior, or power sequencing.
- The file appears generated or vendor-derived; formatting and naming regularity should be preserved.
- Many lane/register blocks are repetitive but not always semantically identical. Bulk search/replace across `X4_0`, `X4_1`, lane numbers, or `CMN` banks could introduce subtle mismatches.
- The chunk begins and ends mid-file, so include guards, provenance comments, and adjacent macro context are not visible.
- Some macro names are extremely long and differ only by small tokens such as `RAWCMN` vs `RAWCMNX`, `X4_0` vs `X4_1`, lane index, bank, and register number; typo risk is significant.

Study notes: read this as a register-default data table, not algorithmic code. The useful structure is in the naming convention: hardware instance, sub-block, memory bank, register index, and `_DEFAULT` value. For audits, compare patterns across lanes and PHY instances, but treat deviations as potentially intentional unless confirmed against the source register spec or generated-register pipeline.

### Chunk 5: `chunk-dbc3a4215c83-00005-of-00008`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`

This chunk is a generated-style AMDGPU NBIO register-default header. It consists almost entirely of C preprocessor constants mapping NBIO/PHY-related register symbolic names to reset/default 32-bit hex values. The visible region covers large portions of Synopsys/DWC `E12MP_PHY_X4_NS` PCIe PHY default programming for instances `X4_1` and start of `X4_2`, plus small KPFIFO/KPNP blocks.

Important symbol families:

- `smnDWC_E12MP_PHY_X4_NS_X4_1_*_DEFAULT`: default values for the first visible x4 PHY instance.
- `RAWLANE0` through `RAWLANE3`: per-lane PCS/PMA/FSM/AON/IRQ/TX/RX defaults. The four lanes repeat nearly identical values, e.g. TX override defaults `0x5b`, RX override defaults `0x8c`, PMA lane override defaults `0x3`, TX FSM control `0xde`, RX LOS mask `0x107`.
- `RAWLANEX` and `LANEX`: generic lane template defaults used after explicit lane instances.
- `SUP` / `SUPX`: supervisor/common PHY defaults, including IDCODEs, reference clock overrides, MPLL A/B overrides, spread-spectrum clocking defaults, RTUNE defaults, and analog defaults.
- `RAWCMN*` / `RAWCMNX*`: dense common-memory banks, apparently indexed as `B<n>_R<n>`, with many non-zero initialization words and zero-filled trailing banks.
- `KPFIFO1_*`: small FIFO-related defaults, all zero in this chunk.
- `KPNP_SNPS1_*`: KPNP/PHY control defaults, including `KPNP_PMA_CONTROL1_DEFAULT 0x000000b1`, `KPNP_PMA_CONTROL2_DEFAULT 0x00000004`, lane soft reset default `0xff`, and reset control default `0x1`.
- `X4_2_*`: a second x4 PHY instance begins near the end, with similar supervisor and lane defaults but different visible IDCODE values: `SUP_DIG_IDCODE_LO_DEFAULT 0x000074cd`, `SUP_DIG_IDCODE_HI_DEFAULT 0x00000733`.

Dependencies are purely preprocessor-level: there are no functions, structs, includes, types, or conditional compilation visible in this chunk. Consumers elsewhere are expected to include this header and reference these macros when comparing, initializing, dumping, or documenting NBIO 6.1 register reset values.

Integration role: this file is ABI/binary-tooling-relevant because these symbolic constants encode hardware register reset state for AMD NBIO/PCIe PHY blocks. Driver code or register tooling can use them as authoritative constants without embedding magic numbers directly. The `smn` prefix suggests SMN-addressed register naming, but this chunk only shows defaults, not register addresses or bit fields.

Risks:

- The file appears machine generated; hand edits are high risk because names and values must match hardware specifications.
- Many lane blocks are repetitive. A single wrong copied value in one lane could be hard to notice in review.
- Defaults such as reset, IRQ mask, PLL, SSC, RX/TX power, and calibration timing values may affect hardware bring-up if used for programming rather than passive documentation.
- The chunk starts mid-line/mid-file and ends mid-definition, so header guards, provenance comments, includes, and complete surrounding context are not visible.

Study notes:

- Read macro names hierarchically: `smn` + block/instance + sub-block + register + `_DEFAULT`.
- `RAWLANE0..3` are explicit per-lane defaults; `RAWLANEX`/`LANEX` look like shared lane template defaults.
- `SUP`/`SUPX` covers common PHY supervisor state, while `RAWCMN*` banks look like packed common-memory/register-bank initialization tables.
- Most status/counter fields default to zero; notable non-zero defaults cluster around PLL/clock setup, TX/RX power states, RX adaptation, slicer/DFE offsets, reset bits, and IDCODEs.

### Chunk 6: `chunk-dbc3a4215c83-00006-of-00008`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`

This chunk is a generated-style AMDGPU ASIC register default header for NBIO 6.1, specifically a dense run of `#define` constants named `smnDWC_E12MP_PHY_X4_NS_X4_2_*_DEFAULT`. It contains no functions or types, only compile-time default values for SMN/DWC PCIe/PHY-related registers.

Important symbol families visible:

- `LANE3_*`, `LANEX_*`, and `RAWLANE{0..3}_*`: per-lane PHY defaults for PCS/PMA transfer signals, FSM status/control, AON adaptation/offset registers, IRQ control, TX/RX control, CDR/VCO calibration, RX adaptation, statistics, and analog TX/RX defaults.
- `RAWCMN_DIG_MEM_CMN{2..6}_B*_R*_DEFAULT` and `RAWCMNX_DIG_MEM_CMN*`: large indexed blocks of common PHY microcode/config memory defaults. The repeated `B0..B7` and `R0..R31` naming suggests bank/register slots rather than semantically named fields.
- `SUPX_DIG_*` / `SUPX_ANA_*`: supervisor/common PLL and reference-clock defaults, including MPLLA/MPLLB override inputs, SSC settings, power-control timing thresholds, RTUNE values, and analog PLL miscellaneous defaults.
- Many defaults are zero, but nonzero values such as `0x00000043`, `0x00005000`, `0x00000d00`, `0x00005200`, `0x0000894a`, `0x000000de`, `0x00007d09`, `0x000003ff`, and repeated `0x00000080`/`0x00000800` are likely hardware-reset or firmware-programming constants.

Dependencies and integration role:

- This header is meant to be included by AMDGPU/NBIO register programming code or generated register tables that need symbolic reset/default values.
- The `smn` prefix indicates System Management Network register naming; consumers likely pair these `_DEFAULT` constants with address and mask headers from the same ASIC register tree.
- Because this is a header of preprocessor constants, there is no runtime dependency in this chunk beyond C preprocessing and whatever driver code includes it.

Risks and maintenance notes:

- Values are hardware-contract data. A one-bit change can affect PCIe PHY bring-up, PLL behavior, lane training, power states, IRQ behavior, calibration, or link stability.
- The chunk is partial: it starts mid-file after a bare `0x00000008` and ends at a truncated `#defi`, so include guards, generation metadata, surrounding register families, and complete final definitions are not visible.
- Repeated lane blocks for `RAWLANE0` through `RAWLANE3` appear intentionally identical in this visible region. Manual edits risk inconsistent lane defaults.
- `RAWCMN` and `RAWCMNX` blocks visibly duplicate long sequences; these may represent concrete and wildcard/common variants. Treat differences, if any, as significant rather than cleanup opportunities.
- The file is ABI/binary-tooling relevant in the sense that constants drive low-level hardware programming, but this chunk exposes no binary format, struct layout, syscall ABI, or executable logic.

Study notes:

- Read names hierarchically: `smn` + DWC PHY instance + lane/common/supervisor region + register group + `_DEFAULT`.
- For debugging, compare consumers against corresponding address/mask headers, not just this default header; these values only say what to write or expect, not where fields live.
- The highest-signal areas in this chunk are PLL/supervisor defaults, lane TX/RX power and calibration controls, IRQ masks/clears, and RX adaptation/CDR defaults.

### Chunk 7: `chunk-dbc3a4215c83-00007-of-00008`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`

This chunk is a generated-style AMDGPU NBIO 6.1 register-default header. It contains only C preprocessor `#define` constants mapping SMN/NBIO register symbolic names to reset/default hexadecimal values. The visible portion is dominated by Synopsys/DWC E12MP PHY x4 PIPE/PCS register defaults, plus small KPFIFO/KPNP blocks.

Important symbol patterns:
- `smnDWC_E12MP_PHY_X4_NS_X4_2_*_DEFAULT` and `smnDWC_E12MP_PHY_X4_NS_X4_3_*_DEFAULT`: default values for PHY instances `X4_2` and `X4_3`.
- `SUP_DIG_*`, `SUP_ANA_*`: supervisor/common digital and analog PLL/reference-clock/RTUNE defaults.
- `LANE0` through `LANE3`: per-lane digital/analog TX/RX, power-state, VCO calibration, CDR, DPLL, adaptation, status, and analog override defaults.
- `RAWCMN_DIG_MEM_CMN2` through `CMN6`: large indexed memory/register tables using bank/register names like `B0_R0`.
- `RAWLANE0`, `RAWLANE1`, and earlier `RAWLANEX`: lane PCS/PMA/FSM/AON/IRQ/TX/RX control defaults.
- `smnKPFIFO2_*_DEFAULT`: KPFIFO2 FIFO/reset defaults.
- `smnKPNP_SNPS2_*_DEFAULT`: KPNP PHY control/reset defaults, including nonzero defaults such as `KPNP_PMA_CONTROL1_DEFAULT 0x000000b1`, `KPNP_PMA_CONTROL2_DEFAULT 0x00000004`, `KPNP_LANE_SOFT_RESET_DEFAULT 0x000000ff`, and `REG_RST_CTRL_DEFAULT 0x00000001`.

Dependencies are implicit: this header depends on inclusion by AMDGPU/NBIO register programming code that already knows the corresponding register addresses from sibling `*_offset.h` or similar generated headers. There are no functions, structs, includes, conditionals, or type definitions visible in this chunk.

Integration role: these macros provide canonical reset/default values for low-level GPU NBIO/PHY initialization, diagnostics, register dumps, or generated register tables. The names encode hardware block, PHY instance, lane, sub-block, and field/register identity, allowing driver code or tooling to pair offsets with expected defaults.

Risks:
- The file is highly hardware-specific; changing a literal can alter PHY/PCIe behavior, PLL timing, lane training, reset behavior, or power-state sequencing.
- Many repeated lane blocks have identical values; mechanical edits can accidentally update only one lane or one PHY instance.
- The chunk begins mid-line (`ne smn...`) and ends mid-symbol, so this view is incomplete and cannot confirm header guards, provenance comments, or full macro coverage.
- Large `RAWCMN_DIG_MEM_*` tables look order-sensitive; even if exposed as independent macros, downstream generated code may assume exact naming and values.

Study notes:
- Treat this as generated register data, not hand-authored logic.
- Compare symbols by prefix hierarchy: instance (`X4_2` vs `X4_3`), scope (`SUP`, `LANE`, `RAWCMN`, `RAWLANE`), then block.
- Repeated defaults like `0x00000080`, `0x00000800`, `0x000001af`, `0x000001b6`, and `0x00000001` appear throughout calibration/status tables; they are not self-describing without the matching register spec.
- For audits, diff against adjacent generated headers or hardware XML/register source rather than trying to infer semantics from macro names alone.

### Chunk 8: `chunk-dbc3a4215c83-00008-of-00008`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`

This chunk is a generated-style AMDGPU NBIO 6.1 register-default header. It contains only preprocessor constants mapping register/default-value names to 32-bit hex literals, ending the file with `#endif`. The visible region is dominated by Synopsys/DWC PCIe PHY default values, NBIF virtual-function defaults, and Syshub indirect register defaults.

Important symbol families:

- `smnDWC_E12MP_PHY_X4_NS_X4_3_*_DEFAULT`: defaults for a DWC E12MP PHY x4 instance, including raw lane PCS/PMA/FSM/AON/IRQ/TX/RX control, supervisor PLL/RTUNE blocks, lane-wide analog/digital controls, and large `RAWCMNX_DIG_MEM_CMN*` memory table defaults.
- `smnKPFIFO3_*_DEFAULT`: defaults for KPFIFO3 lane FIFO and PCS/PMA soft reset controls.
- `smnKPNP_SNPS3_*_DEFAULT`: defaults for KPNP/Synopsys PHY metadata, PMA control, lane reset, and register reset control.
- `mmBIF_BX_DEV0_EPF0_VF{0..15}_*_DEFAULT`: repeated per-virtual-function NBIF/BIF defaults for MM index/data registers, BME/atomic status, doorbell aperture control, HDP coherency flush, GPU HDP flush request/done, transaction pending, mailbox buffers/control/interrupt, and VMHV mailbox.
- `ixSYSHUB_MMREG_IND_*_DEFAULT`: Syshub indirect defaults for dynamic/static clock controls, QoS, client controls, MGCG, scratch, NIC400 function modifiers, and transaction/idle-related registers.

Dependencies are purely textual C preprocessor usage. There are no includes, types, functions, structs, or executable logic in this chunk. Consumers must pair these `_DEFAULT` macros with corresponding address, mask, and shift headers elsewhere; this file alone provides reset/default literal values, not register locations or bitfield semantics.

Integration role: the header is part of AMD DRM ASIC register metadata. It likely supports low-level bring-up, reset-state comparison, register initialization tables, diagnostics, or generated register access code where NBIO 6.1 hardware defaults need stable symbolic names.

Risks and study notes:

- The chunk begins mid-token (`_X4_3_RAWLANE1...`), so the first visible line may be a truncated macro from the previous chunk.
- Many values are repeated across lanes and VFs; manual edits are high-risk because a single copy/paste mismatch can silently alter hardware programming assumptions.
- `RAWCMNX_DIG_MEM_CMN*` entries look like dense firmware/microcode-style tables encoded as register defaults; they should be treated as opaque hardware data unless matched against authoritative register specs.
- Per-VF register groups are structurally identical for VF0 through VF15, with `DOORBELL_SELFRING_GPA_APER_CNTL_DEFAULT` consistently `0x00000100` and most mailbox/HDP/status defaults zero.
- Nonzero defaults worth noticing include PHY PLL/timing/power/adaptation values, lane reset defaults such as `KPNP_LANE_SOFT_RESET_DEFAULT 0x000000ff`, Syshub QoS/client defaults like `0x0000001e` and `0x20200000`, and clock-gating defaults such as `ixSYSHUB_MMREG_IND_SYSHUB_CG_CNTL_DEFAULT 0x00082000`.
- Because these are ABI/binary-tooling-relevant hardware constants, generated ordering, naming, and literal formatting are part of the practical interface for downstream register tooling and should remain stable.
