# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/chip.c

Source group: `group-002784-69226edd91b6`
Grouped report: `Docs/researches/groups/group-002784-69226edd91b6_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/chip.c`
- Purpose: chip/backplane discovery and low-level core control for brcmfmac, including SB vs AI/AXI enumeration, core reset/disable paths, RAM sizing, passive/active transitions, and save-restore capability detection.
- Important symbols: `struct brcmf_chip_priv` owns bus ops/context and the discovered core list; `struct brcmf_core_priv` extends public core metadata with `wrapbase`; `brcmf_chip_attach()` drives `prepare -> recognition -> setup`; `brcmf_chip_recognition()` selects SB/AI handlers and enumerates cores; `brcmf_chip_get_raminfo()` derives `ramsize/rambase/srsize`.
- Enumeration/configuration details: SB chips are hardcoded around BCM4329 addresses; AI chips are parsed from DMP EROM via `brcmf_chip_dmp_erom_scan()` and descriptor helpers. `brcmf_chip_tcm_rambase()` is a large chip-ID switch and is critical for CR4/CA7 RAM mapping.
- Dependencies: relies on bus callbacks in `brcmf_buscore_ops`, kernel BCMA/SSB register definitions, chipcommon register layout/macros, and external helpers like `brcmf_chip_get_core()`, `brcmf_chip_get_d11core()`, and logging from `debug.h`.
- Integration role: this is the abstraction layer between transport-specific MMIO access and higher-level firmware loading/bring-up. `common.c` uses `brcmf_chip_name()`, and bus code is expected to provide `read32/write32/reset/setup/activate`.
- Risks/study notes: many paths are chip/revision-specific and depend on exact register semantics; EROM parsing silently skips malformed components in some cases; incorrect `rambase` tables or reset ordering would break firmware boot; passive-mode handling differs materially between CM3, CR4, and CA7 and is worth tracing alongside bus-specific activation.
