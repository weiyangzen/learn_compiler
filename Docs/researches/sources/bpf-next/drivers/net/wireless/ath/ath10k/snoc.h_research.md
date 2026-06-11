# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/snoc.h

Source group: `group-002725-f57661aae9f0`
Grouped report: `Docs/researches/groups/group-002725-f57661aae9f0_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/snoc.h`
- Purpose: private declarations for the SNOC backend.
- Important symbols: `struct ath10k_snoc_drv_priv`, `ath10k_snoc_pipe`, `ath10k_snoc_target_info`, `enum ath10k_snoc_flags`, and the main `struct ath10k_snoc` holding CE state, IRQs, power resources, firmware/IOMMU state, notifier, flags, and pending IRQ bitmap.
- Configuration: `CE_COUNT_MAX`-sized arrays are the structural backbone; flags capture registration, unregistering, modem state, recovery, and host-capability quirks.
- Dependencies: `hw.h`, `ce.h`, `qmi.h`, notifier and Linux device/power abstractions.
- Integration role: shared state container accessed by nearly every function in `snoc.c`, plus exported crash/fw-indication declarations.
- Risks/study notes: the struct mixes firmware mapping state, platform resources, transport state, and recovery flags, so lifecycle ordering matters. `use_tz` flips the firmware-loading strategy and should be tracked through probe/deinit paths.
