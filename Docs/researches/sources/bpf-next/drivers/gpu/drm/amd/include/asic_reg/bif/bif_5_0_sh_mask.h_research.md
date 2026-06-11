# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_0_sh_mask.h`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_0_sh_mask.h/chunk-17a9ed666c6a-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_0_sh_mask.h/chunk-17a9ed666c6a-00002-of-00003_research.md` |
| 3 | 524288-696066 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_0_sh_mask.h/chunk-17a9ed666c6a-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-17a9ed666c6a-00001-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_0_sh_mask.h`

Partial view of a generated register-field header for AMD BIF/PCIe hardware block version 5.0. The file is pure preprocessor data: each field is represented as `..._MASK` and `...__SHIFT` constants, so driver code can extract or compose MMIO/config-register bitfields without hardcoding literals.

Important symbol groups visible in this chunk:
- Indirect MM access and basic BIF plumbing: `MM_INDEX`, `MM_INDEX_HI`, `MM_DATA`, `BIF_MM_INDACCESS_CNTL`, `MM_CFGREGS_CNTL`.
- Bus/config control and device-facing state: `BUS_CNTL`, `CONFIG_CNTL`, `CONFIG_MEMSIZE`, `BIF_IOV_FUNC_IDENTIFIER`, `CONFIG_F0_BASE`, `CONFIG_APER_SIZE`, `CONFIG_REG_APER_SIZE`.
- Doorbell, reset, interrupt, coherency, performance, and flush control: `BIF_DOORBELL_*`, `BX_RESET_*`, `INTERRUPT_CNTL*`, `HDP_*FLUSH*`, `GARLIC_FLUSH_*`, `BIF_PERFMON_*`, `BIF_RB_*`, mailbox and VM/virtual reset registers.
- PCI/PCIe config-space fields and standard capabilities: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, BARs, PM, PCIe device/link capability-control-status triplets, MSI/MSI-X, AER, VC, ACS, ATS, PASID, PRI/Page Request, TPH, MC, LTR, ARI, SR-IOV.
- AMD/vendor-specific virtualization support: `BIF_GPUIOV_*` and `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*` encode VF reset, VM init, FB partitioning, MMIO range mapping, scheduling/context offsets, and SR-IOV shadow state.
- Deep PHY/wrapper/PLL/lane-management programming and debug: `PCIE_WRAP_*`, `LM_*`, `PB0_*`, `PCIE_PRBS_*`, `SWRST_*`, `CPM_CONTROL`, `GSKT_CONTROL`. These are low-level bring-up, test, reset, and equalization knobs.

Dependencies and integration role:
- This header has no code-level dependencies beyond the C preprocessor, but its naming strongly implies pairing with companion register-address headers and MMIO access helpers elsewhere in the AMD DRM stack.
- It is ABI/binary-tooling-relevant because these constants define the exact hardware bit layout for programming PCIe/BIF registers, virtualization capabilities, resets, and PHY behavior. Any mismatch against silicon generation would program the wrong bits.

Risks:
- The file is very likely auto-generated from hardware register descriptions; manual edits would be brittle and easy to desynchronize from the source spec.
- Callers must preserve reserved bits and apply masks/shifts correctly; many fields are single-bit enables adjacent to dense multi-bit encodings.
- Version skew is a major hazard: names are specific to `bif_5_0`, but many register concepts recur across ASIC generations with different layouts.
- The presence of standard PCIe capability fields next to AMD-private GPUIOV/PHY registers means misuse can range from benign config bugs to link-training, reset, or virtualization failures.

Study notes:
- Read this as a hardware dictionary, not logic. The value is in grouping related register families and understanding which subsystems exist in BIF 5.0.
- The chunk shows three main layers: high-level BIF/device control, PCIe config/capability exposure, and very low-level wrapper/PHY/PLL tuning.
- For later code tracing, likely high-signal families are `BIF_DOORBELL_*`, `GPU_HDP_FLUSH_*`, `GARLIC_FLUSH_*`, `BIF_RB_*`, `PCIE_*CAP/*CNTL/*STATUS`, `PCIE_SRIOV_*`, and `*_GPUIOV_*`, since those tend to connect directly to runtime driver flows.

### Chunk 2: `chunk-17a9ed666c6a-00002-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_0_sh_mask.h`

This chunk is a partial, mid-file slice of a register bitfield header for AMD BIF 5.0 hardware. It contains only preprocessor constants, not executable logic: each visible field is described by paired `*_MASK` and `*__SHIFT` macros used to extract or assemble register values. The chunk starts and ends in the middle of macro sequences, so it is not a standalone compilable view.

Purpose and important symbols:
- The naming scheme encodes register block, register, and field, e.g. `PB0_RX_GLB_CTRL_REG1__RX_CFG_CDR_FR_GAIN_GEN1_MASK` and matching `__SHIFT`.
- `PB0_*` covers one PHY/port-bank worth of RX/TX/PLL state: `PB0_PLL_*`, `PB0_RX_GLB_CTRL_REG[0-8]`, `PB0_RX_GLB_SCI_STAT_OVRD_*`, `PB0_RX_GLB_OVRD_*`, `PB0_RX_LANE[0-15]_*`, `PB0_TX_GLB_CTRL_*`, `PB0_TX_GLB_LANE_SKEW_CTRL`, `PB0_TX_GLB_SCI_STAT_OVRD_*`, `PB0_TX_GLB_COEFF_ACCEPT_TABLE_REG[0-3]`, `PB0_TX_GLB_OVRD_REG[0-4]`, and `PB0_TX_LANE[0-15]_*`.
- `PB1_*` begins a second, very similar bank but exposes more top-level fabric controls first: `PB1_GLB_CTRL_*`, `PB1_STRAP_*`, `PB1_DFT_*`, `PB1_PLL_RO*`, `PB1_PLL_LC*`, then mirrored `PB1_RX_*` and `PB1_TX_*` families.
- Repeated `GEN1`/`GEN2`/`GEN3` fields show per-link-speed tuning for RX adaptation, CDR, LEQ, FOM, DLL, and TX repeater/driver behavior.
- Repeated `OVRD_EN`/`OVRD_VAL` fields indicate explicit override paths for power, clocks, reset, PLL selection, and TX driver settings.
- Repeated per-lane families `LANE0` through `LANE15` show that the header exposes full 16-lane control/status coverage.
- `PB0_TX_GLB_COEFF_ACCEPT_TABLE_REG[0-3]` and the matching PB1 tables look like bitmaps for accepted TX coefficient/preset entries.

Dependencies and integration role:
- This header depends only on the C preprocessor, but it is meaningful only when paired with register address definitions and MMIO access code elsewhere.
- Its integration role is ABI-adjacent and low-level: callers use these constants to build exact register bit patterns for hardware programming. Any mismatch between mask, shift, and register address would directly affect device behavior.

Risks:
- The file is highly repetitive; manual edits would be error-prone, especially across bank (`PB0` vs `PB1`), lane, and `GEN1/2/3` variants.
- Because there is no inline semantic documentation here, field encodings are opaque; callers must already know valid values.
- The chunk is truncated at both ends, so local research should not assume completeness of any register family.
- These macros are part of hardware-facing binary layout. Renaming, deleting, or changing values would be a hard compatibility break for any code that programs these registers.

Study notes:
- Treat this file as a schema of bit positions, not behavior.
- Read by prefix first: bank (`PB0`/`PB1`), functional block (`RX_GLB`, `TX_GLB`, `PLL_*`, `STRAP`, `DFT`), then register number.
- The visible structure strongly suggests mirrored banks with mostly identical RX/TX programming surfaces, while PB1 additionally exposes more bring-up, strap, debug, and PLL control definitions in this slice.

### Chunk 3: `chunk-17a9ed666c6a-00003-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_0_sh_mask.h`

This chunk is a pure register-bitfield definition header for AMD BIF/PCIe hardware. It exposes `*_MASK` and `*__SHIFT` macros only, with no executable logic. The visible portion covers late-file definitions for TX lane overrides (`PB1_TX_LANE14/15_*`), large blocks of per-port/per-lane PIF control for `PB0_*` and `PB1_*`, PCIe endpoint/control-path registers (`PCIEP_*`, `PCIE_*`, `PCIEMSIX_*`), link-control/equalization/state registers (`PCIE_LC_*`), and BIF reset/powerdown/impedance-calibration controls (`BIF_RFE_*`, `BIF_IMPCTL_*`).

Important symbols are organized by hardware block and naming is consistent: register name, field name, then paired mask/shift macros. Notable groups in this chunk are:
- `PB0_PIF_*` / `PB1_PIF_*`: per-port PHY interface controls for PLL power, TX/RX power states, ready/status delays, override routing, lane ganging, and per-lane override values.
- `PB0_PIF_LANE[0-7]_OVRD{,2}` and mirrored `PB1_*`: dense per-lane override programming for gang mode, freq div, link speed, TX/RX power, FOM, coefficients, and CDR enable/value.
- `PCIE_TX_*`, `PCIE_RX_*`, `PCIE_ERR_CNTL`, `PCIE_FC_*`: transaction-layer sequencing, replay, requester ID, credits, error injection/handling, and receive policy.
- `PCIE_LC_*`: link training, lane width, speed change, equalization, state history, and ASPM/L0s/L1/L23 behavior; these are likely central to bring-up and link-management flows.
- `PCIEMSIX_*`: MSI-X vector address/data/control field encodings.
- `BIF_RFE_*` / `BIF_PWDN_*` / `BIF_IMPCTL_*`: reset fabric, power domain, timeout, MMCFG routing, and impedance calibration knobs.

The main dependency is on code that reads/writes MMIO registers and composes field values using these masks/shifts; this header alone does not define register addresses or helper macros. Its integration role is therefore ABI-critical metadata: any caller using the wrong mask/shift combination will program the wrong hardware bits. Risks are mostly maintenance and correctness risks typical of generated bitfield headers: very high repetition, mirrored `PB0`/`PB1` sections that invite copy/paste mistakes in consumers, no type safety, and many multi-bit control fields where callers must pre-shift and mask carefully. Study notes: treat this as a machine-readable register map, not hand-authored logic; read it by block, track repeated lane patterns once and reuse that mental template, and pay extra attention to control groups that affect link training/equalization (`PCIE_LC_*`) and calibration/reset (`BIF_RFE_*`, `BIF_IMPCTL_*`) because those fields are most likely to have hardware-state side effects.
