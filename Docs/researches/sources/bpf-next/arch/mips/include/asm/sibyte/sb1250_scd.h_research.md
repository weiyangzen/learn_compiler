# Research: sources/bpf-next/arch/mips/include/asm/sibyte/sb1250_scd.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/sibyte/sb1250_scd.h`
- Purpose: register/bitfield catalog for the Sibyte SB1250 System Control/Debug block, covering system revision/config, watchdogs, timers, trace, traps, mailbox, perf counters, and error reporting.
- Important symbols: pervasive `_SB_MAKEMASK/_SB_MAKEVALUE/_SB_GETVALUE` usage from `sb1250_defs.h`; `SYS_SOC_TYPE()` normalizes alternate BCM1250 SOC encodings; revision constants distinguish BCM1250/112x/1480 steppings; many features are gated by `SIBYTE_HDR_FEATURE*`.
- Integration: this header is the ABI contract for low-level board support, early boot, platform drivers, debug tooling, and assembly paths needing exact register layouts.
- Risks/study notes: several visible defects matter because this file is pure hardware ABI. `G_SCD_TREVT_DATAID()` references `M_SCD_TREVT_DATID` (typo, undefined), and `K_SYS_REVISION_PASS3` aliases `K_SYS_REVISION_BCM1250_PASS3` before that macro is defined. Feature-gated fields mean callers must match chip stepping or they may touch nonexistent bits.
