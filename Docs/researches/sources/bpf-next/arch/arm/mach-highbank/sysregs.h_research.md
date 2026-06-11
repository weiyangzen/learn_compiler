# Research: sources/bpf-next/arch/arm/mach-highbank/sysregs.h

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-highbank/sysregs.h`
- Purpose: system-register offsets and inline power-request helpers for Highbank.
- Important symbols: `HB_SREG_A9_PWR_REQ`, `SREG_CPU_PWR_CTRL(c)`, `highbank_set_core_pwr()`, `highbank_set_pwr_{suspend,shutdown,soft_reset,hard_reset}()`, `highbank_clear_pwr_request()`.
- Dependencies/integration/risk: helpers branch between SCU power-mode writes and direct system-register writes depending on `scu_base_addr`; these are central to reset, poweroff, and suspend behavior.
