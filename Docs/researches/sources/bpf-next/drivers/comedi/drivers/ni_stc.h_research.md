# Research: sources/bpf-next/drivers/comedi/drivers/ni_stc.h

Source group: `group-001210-5e3b6f1bbdf1`
Grouped report: `Docs/researches/groups/group-001210-5e3b6f1bbdf1_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_stc.h`
- Purpose: major hardware-definition header for NI DAQ-STC, E-series, 611x/6143, and M-series register programming, plus NI board/private-driver metadata.
- Important symbols/configuration:
  - Hundreds of register offsets and bitfield macros for AI/AO/counter/DIO/RTSI/PFI/PLL/CDIO control, such as `NISTC_AI_MODE1_CONVERT_SRC(x)`, `NISTC_RTSI_TRIG_DIR_SUB_SEL1`, `NI_M_PFI_OUT_SEL_REG(x)`, `NI_M_PLL_CTRL_*`.
  - Family-specific register regions for PCI E-series, 611x, 6143, and M-series.
  - Enums: `ai_gain_*`, `caldac_enum`, `ni_reg_type`.
  - `struct ni_board_struct`: board capabilities and calibration metadata.
  - `struct ni_private`: driver state, soft copies of hardware routing registers, DMA channels/rings, calibration storage, board-family flags, and `struct ni_route_tables routing_tables`.
- Dependencies: `ni_tio.h`, `ni_routes.h`, kernel types/macros like `BIT`, `spinlock_t`.
- Integration role:
  - This is the hardware-programming substrate beneath the abstract route tables.
  - Route/value tables ultimately correspond to selector fields defined here, especially RTSI/PFI mux fields and AI/AO/counter source selectors.
  - `ni_private` shows where route-management state is cached in the driver.
- Risks:
  - Huge surface area with cross-family overloads; the same conceptual route may use different selectors/registers per family.
  - Comments explicitly document undocumented or ambiguous RTSI direction semantics.
  - Soft-copy fields in `ni_private` imply careful synchronization requirements when multiple subsystems touch routing state.
- Study notes: if the route-table files say what is legal and what numeric selector to use, `ni_stc.h` says where that selector is written and what extra control bits/direction state accompany it.
