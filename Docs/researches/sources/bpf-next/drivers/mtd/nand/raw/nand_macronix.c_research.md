# Research: sources/bpf-next/drivers/mtd/nand/raw/nand_macronix.c

Source group: `group-002342-118150e15904`
Grouped report: `Docs/researches/groups/group-002342-118150e15904_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/nand_macronix.c`
- Purpose/integration: Macronix manufacturer hook layer that augments ONFI-discovered chips with read-retry, randomizer OTP enablement, block protection lock/unlock ops, deep-power-down suspend/resume, and OTP access for selected `MX30LFxG18AC` parts.
- Important symbols/deps: `macronix_nand_onfi_init()`, `macronix_nand_fix_broken_get_timings()`, `macronix_nand_block_protection_support()`, `macronix_nand_deep_power_down_support()`, `macronix_nand_setup_otp()`, exported through `macronix_nand_manuf_ops.init`. Uses ONFI feature addresses `0xA0`, `0xB0`, `0x90`, `nand_{get,set}_features()`, `nand_{read,prog}_page_op()`, target select helpers, and DT property `mxic,enable-randomizer-otp`.
- Risks/study notes: most feature operations hard-code target 0. `__macronix_30lfxg18ac_rw_otp()` always returns the final OTP-disable result, so an earlier read/write failure can be overwritten on return; OTP locking is intentionally unsupported because lock state is not readable from hardware.
