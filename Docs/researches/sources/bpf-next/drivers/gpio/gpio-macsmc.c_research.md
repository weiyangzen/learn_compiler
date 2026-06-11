# Research: sources/bpf-next/drivers/gpio/gpio-macsmc.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-macsmc.c`
- Purpose: Apple SMC PMU GPIO driver exposing up to 64 SMC `gPxx` keys as GPIOs.
- Important symbols/configuration: low-level commands like `CMD_INPUT`, `CMD_OUTPUT`, `CMD_PINMODE`, `CMD_IRQ_MODE`, and `CMD_CONFIG` are encoded into 32-bit SMC transactions; valid-mask discovery binary-searches the SMC keyspace to find the first GPIO key, then scans contiguous `gP00..gPff` keys; direction detection falls back from `CMD_PINMODE` to `CMD_IRQ_MODE`.
- Dependencies/integration: platform driver under Apple SMC MFD (`apple,smc-gpio`); depends on `apple_smc_rw_u32()`, `apple_smc_write_u32()`, and key enumeration APIs.
- Risks/study notes: mode changes and IRQs are explicitly not implemented; `set()` writes output values without first forcing output mode; valid mask depends on SMC key ordering and contiguous GPIO key layout.
