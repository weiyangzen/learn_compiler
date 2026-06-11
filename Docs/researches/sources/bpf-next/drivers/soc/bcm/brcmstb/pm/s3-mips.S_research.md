# Research: sources/bpf-next/drivers/soc/bcm/brcmstb/pm/s3-mips.S

Source group: `group-003286-74b610b5932a`
Grouped report: `Docs/researches/groups/group-003286-74b610b5932a_research.md`

## `sources/bpf-next/drivers/soc/bcm/brcmstb/pm/s3-mips.S`
- Purpose: assembly deep-standby (S3) transition and warm re-entry path for BMIPS.
- Important symbols: `gp_regs` buffer is populated with GPRs plus saved `CP0_STATUS`; `s3_reentry` label is stored in AON SRAM by C code; `PM_WARM_CONFIG` powers down, then re-entry clears branch prediction structures, resets MMU basics, calls `plat_wired_tlb_setup`, restores saved registers, and returns.
- Dependencies/integration: entered from `brcm_pm_do_s3()` call in `pm-mips.c`; `s3_reentry` address is written by `brcmstb_pm_s3()` for firmware/hardware resume routing.
- Risks: only a narrow architectural state subset is handled in assembly; assumes `gp_regs` storage survives and is cache-written back before standby; resume path depends on BMIPS-specific CP0 registers and warm restart vector semantics.
- Study notes: cache writeback explicitly flushes at least 64 bytes around `gp_regs`, matching the saved register block.
