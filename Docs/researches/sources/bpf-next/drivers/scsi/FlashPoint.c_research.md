# Research: sources/bpf-next/drivers/scsi/FlashPoint.c

Source group: `group-003168-0f698b9c9096`
Grouped report: `Docs/researches/groups/group-003168-0f698b9c9096_research.md`

## `sources/bpf-next/drivers/scsi/FlashPoint.c`

Purpose: monolithic BusLogic FlashPoint SCCB manager implementation for Harpoon-family PCI SCSI HBAs, compiled only under `CONFIG_SCSI_FLASHPOINT`. It handles adapter probe/reset, EEPROM/NVRAM access, SCAM ID assignment, command queueing, SCSI phase handling, bus-master DMA, and interrupt service.

Important symbols/configuration:
- Core adapter/user-visible state: `struct sccb_mgr_info`, `struct sccb`, `struct sccb_card`, `struct sccb_mgr_tar_info`, `struct nvram_info`.
- Global tables: `FPT_sccbMgrTbl[MAX_CARDS][MAX_SCSI_TAR]`, `FPT_BL_Card[MAX_CARDS]`, `FPT_scamInfo[]`, `FPT_nvRamInfo[]`.
- Entry points: `FlashPoint_ProbeHostAdapter`, `FlashPoint_HardwareResetHostAdapter`, `FlashPoint_StartCCB`, `FlashPoint_AbortCCB`, `FlashPoint_InterruptPending`, `FlashPoint_HandleInterrupt`, `FlashPoint_ReleaseHostAdapter`.
- Hardware abstraction is entirely macro-based port I/O: `RD_HARPOON`, `WR_HARPOON`, `RDW_HARPOON`, `WR_HARP32`, plus register offsets like `hp_intstat`, `hp_scsisig`, `hp_ee_ctrl`.
- Negotiation/state flags are dense and central: target flags (`TAR_SYNC_MASK`, `WIDE_NEGOCIATED`, `TAG_Q_TRYING`), card flags (`F_HOST_XFER_ACT`, `F_GREEN_PC`, `F_NEW_SCCB_CMD`), SCCB status/host error codes.

Dependencies/integration role:
- Depends on Linux port-I/O helpers and SCSI constants/macros not defined here (`IDENTIFY`, `ABORT_TASK`, `REQUEST_SENSE`, `SAM_STAT_*`, `struct blogic_sg_seg`, `struct blogic_ccb`, `struct fpoint_info`).
- Final inline wrappers adapt the private SCCB manager ABI to BusLogic-facing types, so this file is the FlashPoint backend inside the broader `BusLogic` driver.
- Tied to `Kconfig`/`Makefile`: only built when `SCSI_BUSLOGIC` and `SCSI_FLASHPOINT` are enabled.

Risks:
- Strong 32-bit assumptions: pointers are stored/truncated through `u32` (`SensePointer`, DMA address setup, `DataPointer` casts), matching the Kconfig note that FlashPoint support is only for 32-bit x86.
- Global mutable state is shared across all cards; no locking is visible here, so correctness depends on higher-level serialization/IRQ discipline.
- Heavy use of busy-wait loops and hardware polling (`while (...) {}`) means hangs/timeouts are possible on wedged hardware.
- Scatter/gather code uses raw pointer arithmetic and packed hardware formats; any mismatch with external `struct blogic_sg_seg` layout would be fatal.
- `FPT_default_intena` is global, not per-card.

Study notes:
- Read top-down as subsystems: probe/reset/NVRAM; queue management; interrupt/phase engine; negotiation (sync/wide); DMA/data transfer; SCAM; EEPROM helpers.
- `FPT_autoLoadDefaultMap()` is key: it programs the automation RAM micro-sequence that many later handlers assume.
- Queue lifecycle is spread across `FPT_queueAddSccb`, `FPT_queueSearchSelect`, `FPT_queueDisconnect`, `FPT_queueCmdComplete`, and `FPT_queueFlush*`.
- Negotiation state transitions are encoded in `Sccb_scsistat` plus per-target `TarStatus`; follow `FPT_ssel`, `FPT_stsyncn`, `FPT_stwidn`, `FPT_phaseBusFree`, and `FPT_autoCmdCmplt`.
