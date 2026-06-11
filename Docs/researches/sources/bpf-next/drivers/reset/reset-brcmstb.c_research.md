# Research: sources/bpf-next/drivers/reset/reset-brcmstb.c

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/reset-brcmstb.c`
Purpose: Generic Broadcom STB SW_INIT-style reset controller spanning multiple banks.

Important symbols/configuration: Banked layout uses `SW_INIT_SET`, `SW_INIT_CLEAR`, `SW_INIT_STATUS` with `SW_INIT_BANK_SIZE`; `nr_resets` is computed from mapped resource size times 32 bits per bank.

Dependencies/integration: Platform driver, one MMIO resource, default 1-cell reset translation.

Risks/study notes: Runtime capacity depends on DT resource length, so an incorrectly sized resource truncates available reset IDs. Deassert includes a 100–200 µs sleep to cover hardware settling time.
