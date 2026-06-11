# Research: sources/bpf-next/drivers/scsi/nsp32.h

Source group: `group-003249-2d78470b38af`
Grouped report: `Docs/researches/groups/group-003249-2d78470b38af_research.md`

## `sources/bpf-next/drivers/scsi/nsp32.h`
- **Purpose:** Central hardware/software contract for the PCI/CardBus driver: PCI IDs, register map, bitfields, DMA structure layouts, per-target/per-LUN state, timing constants, and helper macros.
- **Important symbols/config:** Register definitions such as `IRQ_STATUS`, `TRANSFER_CONTROL`, `SCSI_EXECUTE_PHASE`; protocol constants like `SDTR_*`, `ASYNC_OFFSET`, `TO_SYNCREG`; DMA structs `nsp32_sgtable`, `nsp32_sglun`, `nsp32_autoparam`; runtime structs `nsp32_lunt`, `nsp32_target`, `nsp32_hw_data`.
- **Dependencies/integration:** Consumed directly by `nsp32.c`, `nsp32_io.h`, and `nsp32_debug.c`. The packed little-endian DMA structs are ABI-relevant because firmware/ASIC DMA reads them exactly as laid out.
- **Risks:** `NSP32_SG_TABLE_SIZE` is computed from `sizeof(nsp32_sgtable) * NSP32_SG_SIZE * MAX_TARGET * MAX_LUN`, but each `nsp32_sglun` actually contains `NSP32_SG_SIZE + 1` entries, so the size macro appears short by one entry per LUN. Several booleans and comments use inverted “0 means enabled/default” semantics, which matches some call sites but is easy to misread.
- **Study notes:** This file is the best place to decode the state machine in `nsp32.c`; keep the register and execute-phase bits open while reading ISR and message handling code.
