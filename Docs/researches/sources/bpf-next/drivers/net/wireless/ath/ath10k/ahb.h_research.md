# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/ahb.h

Source group: `group-002720-f1828efbb471`
Grouped report: `Docs/researches/groups/group-002720-f1828efbb471_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/ahb.h`
- Purpose: AHB-specific state and register constants for ath10k.
- Important symbols/config: `struct ath10k_ahb` stores platform device, mapped memory regions, IRQ, three clocks, and five reset controls. Under `CONFIG_ATH10K_AHB`, the header defines GCC/TCSR base addresses, scratch/core/halt registers, halt timing, and exported `ath10k_ahb_init/exit`.
- Dependencies/integration: `ahb.c` uses this state directly for resource acquisition and reset/clock sequencing. The non-AHB stub implementations allow common code to call `ath10k_ahb_init/exit` unconditionally.
- Risks/study notes: register constants are very platform-specific; mistakes here are catastrophic rather than recoverable. Keep this file paired with `ahb.c` while studying reset and halt flow.
