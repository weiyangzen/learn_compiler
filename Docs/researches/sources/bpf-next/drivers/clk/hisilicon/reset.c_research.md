# Research: sources/bpf-next/drivers/clk/hisilicon/reset.c

Source group: `group-001102-5811ec87ec24`
Grouped report: `Docs/researches/groups/group-001102-5811ec87ec24_research.md`

## `sources/bpf-next/drivers/clk/hisilicon/reset.c`
Purpose: generic HiSilicon reset controller implementation that encodes reset lines as `(offset << 8) | bit` and manipulates bits directly in a mapped MMIO bank. Key functions are `hisi_reset_of_xlate()`, `hisi_reset_assert()`, `hisi_reset_deassert()`, `hisi_reset_init()`, and `hisi_reset_exit()`.
Dependencies/integration: used by CRG platform drivers; exposes a `reset_controller_dev` to DT consumers. It uses spinlocking around read-modify-write on the reset register block.
Risks/study notes: `hisi_reset_init()` ignores the return value of `reset_controller_register()`, so registration failure would be silent. The encoding convention is entirely local; DT reset specifiers must match the shift/mask scheme exactly.
