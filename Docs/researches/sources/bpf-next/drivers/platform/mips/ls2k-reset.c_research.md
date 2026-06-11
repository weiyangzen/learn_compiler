# Research: sources/bpf-next/drivers/platform/mips/ls2k-reset.c

Source group: `group-003075-0a0b19d9d664`
Grouped report: `Docs/researches/groups/group-003075-0a0b19d9d664_research.md`

## `sources/bpf-next/drivers/platform/mips/ls2k-reset.c`
- Purpose: Early reset/poweroff support for Loongson-2K1000 PM registers.
- Key symbols: `ls2k_restart()` writes `RST_CNT`; `ls2k_poweroff()` clears `PM1_STS` then programs `PM1_CNT` with sleep-enable/soft-off bits.
- Dependencies: device tree lookup for `"loongson,ls2k-pm"`, `of_iomap()`, global reboot hooks `_machine_restart` and `pm_power_off`.
- Integration role: `arch_initcall(ls2k_reset_init)` wires board-specific MMIO-backed power control into generic kernel restart/shutdown paths.
- Risks/study notes: `base` is global singleton state; no unmap/remove path because it is initcall-style setup; failure leaves platform on default reboot/poweroff handlers.
