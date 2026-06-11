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

## `sources/bpf-next/drivers/scsi/Kconfig`

Purpose: defines the SCSI subsystem’s build-time configuration tree, from core mid-layer support through transport classes and low-level host drivers.

Important symbols/configuration:
- Core enablement: `SCSI_MOD`, `SCSI_COMMON`, `SCSI`, `SCSI_DMA`, `SCSI_PROC_FS`, `SCSI_SCAN_ASYNC`, `SCSI_LOGGING`.
- Peripheral drivers: `BLK_DEV_SD`, `CHR_DEV_ST`, `BLK_DEV_SR`, `CHR_DEV_SG`, `CHR_DEV_SCH`, `SCSI_ENCLOSURE`.
- Transport classes: `SCSI_SPI_ATTRS`, `SCSI_FC_ATTRS`, `SCSI_ISCSI_ATTRS`, `SCSI_SAS_ATTRS`, `SCSI_SRP_ATTRS`.
- Low-level driver gate: `menuconfig SCSI_LOWLEVEL`.
- Relevant to FlashPoint/BusLogic: `SCSI_BUSLOGIC` is `tristate` on `SCSI && PCI && HAS_IOPORT`; `SCSI_FLASHPOINT` is a subordinate `bool` depending on `SCSI_BUSLOGIC && PCI && HAS_IOPORT`.

Dependencies/integration role:
- Encodes selection relationships used by the build system, e.g. `SCSI` selects `SCSI_COMMON`, `SG_POOL`, `SCSI_DMA if HAS_DMA`.
- Pulls in nested driver menus via `source "drivers/scsi/.../Kconfig"`.
- Documents a platform constraint for FlashPoint support: “only available for 32-bit x86 configurations,” even though that restriction is stated in help text rather than an explicit `depends on X86 && !64BIT` here.

Risks:
- Some constraints are documentary rather than enforced in dependency logic; FlashPoint’s 32-bit limitation is an example.
- `SCSI_FLASHPOINT` is `bool`, not `tristate`, so it is compiled into `BusLogic` rather than independently modularized.
- The large dependency graph means symbol selection order matters; incorrect assumptions in help text can drift from actual build constraints.

Study notes:
- For this subset, trace `SCSI_BUSLOGIC` -> `SCSI_FLASHPOINT` first.
- Separate “core subsystem” options from “transport attributes” and “low-level drivers”; the file is mostly build topology, not implementation policy.
- Help text often captures non-obvious ABI/platform assumptions that the C sources rely on.

## `sources/bpf-next/drivers/scsi/Makefile`

Purpose: kbuild manifest for `drivers/scsi`, controlling object composition, link order, conditional subdirectories, generated files, and a few per-object compiler flags.

Important symbols/configuration:
- Core ordering rule is explicit: SCSI core first, then HBA drivers, then peripheral drivers.
- Relevant mapping: `obj-$(CONFIG_SCSI_BUSLOGIC) += BusLogic.o`; there is no separate `FlashPoint.o`, implying FlashPoint code is compiled into `BusLogic.o`/its compilation unit.
- Core object aggregation: `scsi_mod-y += scsi.o hosts.o scsi_ioctl.o ...`; optional pieces keyed off `CONFIG_SCSI_CONSTANTS`, `CONFIG_SCSI_DMA`, `CONFIG_SCSI_PROC_FS`, etc.
- Generated source: `scsi_devinfo_tbl.c` is built from `include/scsi/scsi_devinfo.h` via `sed`.
- Legacy/generated script hooks: optional firmware generation for `53c700_*` headers.

Dependencies/integration role:
- Mirrors `Kconfig` symbols into actual link products.
- Ensures transport attribute objects initialize before drivers in non-modular builds.
- Includes many shared-object patterns (`esp_scsi.o`, `53c700.o`, `libiscsi.o`) showing how multiple drivers layer over common transport/controller code.

Risks:
- FlashPoint’s inclusion is indirect; understanding final linkage requires inspecting `BusLogic` build composition elsewhere.
- Ordering comments indicate initialization dependencies that could break if refactored casually.
- Generated-file rules (`scsi_devinfo_tbl.c`, optional `53c700_*`) add build-time behavior beyond simple object lists.

Study notes:
- Use this file to answer “what builds when symbol X is enabled,” not behavior questions.
- For FlashPoint specifically, the key fact is negative: enabling `CONFIG_SCSI_FLASHPOINT` does not add a standalone object here, so its gating happens inside the BusLogic compilation path.
- The `obj-*` list is also a quick map of reusable SCSI support libraries versus standalone drivers.
