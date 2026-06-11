# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_1_d.h

Source group: `group-001482-078cfc35f81c`
Grouped report: `Docs/researches/groups/group-001482-078cfc35f81c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_1_d.h`

Defines the GMC 8.1 register address map as preprocessor constants. This is a pure hardware-description header: no logic, only numeric MMIO/index values that other code can use to program or inspect the memory controller, VM, ATC, hub, arbitration, sequencing, training, and writeback blocks.

- Purpose: provide symbolic names for register offsets and indexed-debug selectors for this ASIC generation; this is effectively part of the hardware/software ABI.
- Important symbols/configuration:
  - Global/control blocks: `mmMC_CONFIG`, `mmMC_SHARED_*`, `mmMC_CG_CONFIG`, `mmMC_CONFIG_MCD`.
  - Memory arbitration and traffic shaping: dense `mmMC_ARB_*` range, including timing, credits, refresh, harsh bandwidth enforcement, and perf counters.
  - Client interface / hub / crossbar: `mmMC_CITF_*`, `mmMC_HUB_*`, `mmMC_XPB_*`, `mmMC_XBAR_*`.
  - VM/ATC address translation: `mmMC_VM_*`, `mmVM_*`, `mmATC_*`, plus VF-specific offsets such as `mmMC_VM_FB_SIZE_OFFSET_VF0..VF15`.
  - DRAM sequencing/training/PHY bring-up: `mmMC_SEQ_*`, `mmMC_IO_*`, `mmMPLL_*`, `mmDLL_CNTL`, `mmMC_BIST_*`.
  - Indexed debug plumbing: `mmMC_SEQ_TSM_DEBUG_INDEX`/`DATA` with `ixMC_TSM_DEBUG_*`, and `mmMC_SEQ_IO_DEBUG_INDEX`/`DATA` with a very large `ixMC_IO_DEBUG_*` selector table.
  - Display/writeback-facing registers: `mmMCIF_WB*` aliases for WB instances 0..2.
- Dependencies visible here: only the C preprocessor and consumers that include the header. Many names are intentionally paired aliases with identical or patterned addresses, for example generic vs per-instance `mmMCIF_WB*` names.
- Integration role: foundational constants layer for low-level code that reads/writes GMC 8.1 registers. The header organizes the visible programming surface by functional subsystem, so later driver code can stay symbolic instead of hardcoding offsets.
- Risks:
  - Numeric correctness is critical; any bad constant is a silent hardware-programming bug.
  - Aliased names and repeated patterns can hide copy/paste mistakes during maintenance.
  - There is no typing or validation; unrelated subsystems can accidentally use the wrong register family.
  - Indexed debug selectors (`ix*`) must match the corresponding index/data register protocol exactly.
- Study notes:
  - Read this as grouped hardware namespaces: `ARB`, `CITF`, `HUB`, `XPB/XBAR`, `ATC/VM`, `SEQ/IO`, `MCIF_WB`.
  - The `mm` prefixes are direct register offsets; the `ix` prefixes are selector values used after writing a debug index register.
  - The header is most useful alongside field-mask/shift definitions and the code that issues the MMIO accesses, which are not shown here.
