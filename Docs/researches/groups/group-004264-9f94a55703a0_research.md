## `sources/bpf-next/sound/soc/amd/include/acp_2_2_d.h`
Purpose: register address map for AMD ACP 2.2 hardware. It is a pure constant-definition header that names MMIO offsets for the ACP DMA engine, three DSP blocks, DAGB onion/garlic buses, interrupt/status registers, scratch registers, voice-wakeup logic, memory power controls, and three I2S controller blocks.

Important symbols/configuration:
- `mmACP_DMA_*` covers 16 DMA channels with control, descriptor start/count, priority, current descriptor, transfer count, and error status registers.
- `mmACP_DSP0_*`, `mmACP_DSP1_*`, `mmACP_DSP2_*` define per-DSP cache windows, debug, reset, runstall, timer, interrupt, and timeout control.
- `mmACP_AXI2DAGB_*`, `mmACP_DAGB_*` define address translation / memory path programming and performance counters for onion and garlic paths.
- `mmACP_I2SSP_*`, `mmACP_I2SMICSP_*`, `mmACP_I2SBT_*` provide full register maps for speaker, mic/speaker, and Bluetooth I2S instances.
- Global control points include `mmACP_CONTROL`, `mmACP_STATUS`, `mmACP_SOFT_RESET`, `mmACP_EXTERNAL_INTR_*`, `mmACP_FW_STATUS`, `mmACP_TIMER*`, and scratch/power-gating registers.

Dependencies and integration role:
- Intended to be consumed with the matching bitfield headers (`acp_2_2_sh_mask.h`) and enum definitions (`acp_2_2_enum.h`) by low-level ACP drivers that do `readl`/`writel` against MMIO BARs.
- The naming convention matches Linux GPU/audio register programming style where address, mask, and enum layers are split across headers.

Risks:
- No typing or grouping abstractions; callers must know register width, access ordering, and reset semantics externally.
- Dense sequential register naming makes off-by-one channel mistakes easy, especially around repeated DMA/DSP/I2S blocks.
- Offsets are hardware-generation-specific; reuse on newer ACP revisions would be unsafe without a matching compatibility layer.

Study notes:
- Read this as the address layer only.
- The file naturally partitions into DMA, DSP, DAGB, interrupt/power, scratch/voice wakeup, then I2S sub-blocks; that is the fastest way to navigate it.

## `sources/bpf-next/sound/soc/amd/include/acp_2_2_enum.h`
Purpose: symbolic value layer for ACP 2.2 and adjacent AMD graphics/addressing concepts. It defines enums used to program packed register fields without hardcoding numeric literals.

Important symbols/configuration:
- `DebugBlockId` plus `_BY2/_BY4/_BY8/_BY16` provide debug/perf block identifiers at multiple aggregation granularities.
- Surface/tile/addressing enums include `SurfaceEndian`, `ArrayMode`, `PipeTiling`, `BankTiling`, `RowTiling`, `PipeConfig`, `NumBanks`, `BankWidth`, `MacroTileAspect`, `MicroTileMode`, and related address-config enums.
- Format enums cover `DepthFormat`, `ZFormat`, `StencilFormat`, `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, and `IMG_NUM_FORMAT`.
- Perf/memory/power enums include `PERFMON_COUNTER_MODE`, `PERFMON_SPM_MODE`, `MTYPE`, and the `MEM_PWR_*` controls.

Dependencies and integration role:
- Complements the address and mask headers by naming legal field encodings for register writes.
- Some enums are ACP-audio-relevant (`MEM_PWR_*`), while many are generic AMD IP/address-library concepts; visible code suggests this header is broader than only ACP audio control.

Risks:
- The file mixes several semantic domains, so consumers need strong knowledge of which enum belongs to which register field.
- Reserved/unused values are explicitly present; using them accidentally would still compile.
- C `enum` types are not width-constrained, so ABI-sensitive packing must be handled elsewhere.

Study notes:
- Treat it as a reference catalog, not control flow.
- The most practical clusters for ACP work are debug IDs, memory/power enums, and any format/tile enums referenced by register-field packing code in other files.

## `sources/bpf-next/sound/soc/amd/include/acp_2_2_sh_mask.h`
Purpose: bit-mask and shift definitions for ACP 2.2 registers. This is the field-description companion to `acp_2_2_d.h`.

Important symbols/configuration:
- For every important register family there are `__MASK` and `__SHIFT` macros, e.g. `ACP_DMA_CNTL_0__DMAChRun_MASK`, `ACP_SOFT_RESET__SoftResetDMA_MASK`, `ACP_EXTERNAL_INTR_CNTL__DMAIOCMask_MASK`.
- DMA control/status coverage includes channel reset/run/IOC, descriptor indices/counts, transfer counts, and channel error code extraction.
- DSP control fields cover cache window enable/offset/size, clock/reset, runstall, wait mode, vector selection, and debug registers for DSP0-2.
- System-level fields cover DAGB onion/garlic control, error/perf counters, global interrupts, semaphore engine, firmware status, timers, memory power states, scratch registers, and voice wakeup thresholds/status.
- I2S blocks are fully described, including enable bits, clock configuration, FIFO status/masks, DMA enable, component capability, and per-channel settings for `I2SSP`, `I2SMICSP`, and `I2SBT`.

Dependencies and integration role:
- Used with raw MMIO accesses and the address header to assemble/disassemble register values.
- Kernel driver code would typically combine these macros with helpers like `FIELD_PREP`, open-coded shifts, or bit masking during `readl`/`writel`.

Risks:
- The file is mechanically repetitive; copy/paste misuse across channel instances is an obvious maintenance hazard.
- There is no validation that a field belongs to the selected hardware revision or register width.
- Some registers expose both status and ack bits on the same mask; callers must understand write-one-to-clear vs read-only behavior from hardware docs or implementation code.

Study notes:
- The fastest way to use it is by locating the register name from `acp_2_2_d.h`, then matching the same prefix here.
- Repeated per-instance definitions imply strong symmetry across DMA channels, DSP blocks, and I2S ports.

## `sources/bpf-next/sound/soc/amd/mach-config.h`
Purpose: shared machine-selection header for AMD SoC audio platform code. It exposes machine-table declarations and a compact config record used to choose the correct board/machine description.

Important symbols/configuration:
- Flag bits: `FLAG_AMD_SOF`, `FLAG_AMD_SOF_ONLY_DMIC`, `FLAG_AMD_LEGACY`, `FLAG_AMD_LEGACY_ONLY_DMIC`.
- `ACP_PCI_DEV_ID` is fixed at `0x15E2`.
- External machine tables are declared for multiple AMD families/configurations, including RMB, VanGogh, ACP63, and ACP70 variants, with separate SOF, SDW, and combined SOF+SDW tables.
- `struct config_entry` carries `flags`, `device`, and `dmi_table`.

Dependencies and integration role:
- Depends on `sound/soc-acpi.h` for `struct snd_soc_acpi_mach`.
- This is a glue/header contract layer between PCI probing, DMI-based quirks, and platform machine-driver selection.

Risks:
- The same PCI device ID may map to multiple machine-table choices, so correctness depends on external DMI/config logic not shown here.
- Flags are combinable bit values; ambiguous combinations are possible unless constrained by users elsewhere.

Study notes:
- This header is about policy metadata, not hardware control.
- The core item to track in callers is how `config_entry.flags` and `dmi_table` gate selection among the exported machine arrays.

## `sources/bpf-next/sound/soc/amd/ps/Makefile`
Purpose: Kbuild fragment for the Pink Sardine (`ps`) AMD audio platform.

Important symbols/configuration:
- Composite objects: `snd-pci-ps-y := pci-ps.o ps-common.o`.
- Standalone objects: `snd-ps-pdm-dma-y := ps-pdm-dma.o`, `snd-ps-sdw-dma-y := ps-sdw-dma.o`, `snd-soc-ps-mach-y := ps-mach.o`.
- Build toggles:
  - `CONFIG_SND_SOC_AMD_PS` builds the PCI core, PDM DMA, and SoundWire DMA modules/objects.
  - `CONFIG_SND_SOC_AMD_PS_MACH` builds the machine driver object.

Dependencies and integration role:
- Encodes the compilation topology for this platform subdirectory.
- Shows the platform is split into PCI/common core plus separate DMA backends and an optional machine layer.

Risks:
- The object naming suggests loose coupling across several modules; symbol dependencies are not visible here, so config mismatches could surface only at link/load time.
- `ps-mach` is independently gated; enabling core support without machine support is likely valid but feature-limiting.

Study notes:
- This file is the quickest map of the subdirectory architecture.
- `pci-ps.o` + `ps-common.o` forms the main platform unit; PDM and SDW DMA support are built alongside it under the same config.

## `sources/bpf-next/sound/soc/amd/ps/acp63.h`
Purpose: common platform header for ACP6.3, ACP7.0, and ACP7.1 audio support on Pink Sardine-class systems. It centralizes register-range constants, IRQ/stream mapping, runtime limits, device context structs, and platform-ops dispatch.

Important symbols/configuration:
- Platform identity/range: `ACP_DEVICE_ID`, `ACP63_REG_START/END`, revision IDs `ACP63_PCI_REV` through `ACP72_PCI_REV`.
- Power/reset/timeouts: `ACP_SOFT_RESET_SOFTRESET_AUDDONE_MASK`, `ACP63_*PGFSM*`, `ACP70_*PGFSM*`, `ACP63_TIMEOUT`, `ACP70_TIMEOUT`, suspend delay constants.
- PDM capture config: DMA status/interrupt masks, SRAM/PTE/window offsets, period/buffer constraints, `ACP_DMIC_DEV`, `ACP63_DMIC_ADDR`.
- SoundWire config: manager counts, IRQ masks, ring-buffer/FIFO/PTE layout, stream-count limits, and period/buffer constraints.
- Stream/IRQ mapping macros are a key part of the file, e.g. `ACP63_SDW0_DMA_TX_IRQ_MASK(i)`, `ACP63_SDW1_DMA_IRQ_MASK(i)`, `ACP70_SDW1_DMA_RX_IRQ_MASK(i)`.
- Data structures define driver state: `pdm_stream_instance`, `pdm_dev_data`, `sdw_dma_dev_data`, `acp_sdw_dma_stream`, `union acp_sdw_dma_count`, `sdw_dma_ring_buf_reg`, `acp_hw_ops`, and the main `acp63_dev_data`.

Dependencies and integration role:
- Includes `linux/soundwire/sdw_amd.h` and `sound/acp63_chip_offset_byte.h`, so it sits at the intersection of ACP PCI code and AMD SoundWire support.
- `struct acp_hw_ops` abstracts revision-specific behavior; helper inlines (`acp_hw_init`, `acp_hw_deinit`, suspend/resume wrappers, etc.) dispatch through that ops table.
- `acp63_dev_data` is the shared per-device context linking MMIO base, child platform devices, SoundWire context, config flags, pad control state, and per-stream interrupt bookkeeping.

Risks:
- This header is configuration-dense; wrong revision handling could route IRQs or program register windows incorrectly across ACP63/70/71/72 variants.
- Stream arrays are revision- and instance-specific; callers must use the right array for the active `acp_rev`.
- Many magic offsets and IRQ-bit formulas assume exact hardware layout from the included offset header; they are brittle if reused outside these platforms.
- The inline wrappers return `-EOPNOTSUPP` when ops are absent, so callers must handle partially populated `hw_ops`.

Study notes:
- Read this file in layers: platform IDs and timing, then PDM constants, then SoundWire mapping, then the state structs and ops interface.
- The most important architectural concept is that one common context (`acp63_dev_data`) is paired with revision-specific `acp_hw_ops` to hide ACP63 vs ACP70+ differences.
