# Research: sources/bpf-next/drivers/irqchip/irq-bcm7038-l1.c

Source group: `group-002057-04eee9778431`
Grouped report: `Docs/researches/groups/group-002057-04eee9778431_research.md`

## `sources/bpf-next/drivers/irqchip/irq-bcm7038-l1.c`
- Purpose: Broadcom STB 7038-style L1/L2 interrupt controller supporting multiple 32-bit words, optional SMP affinity on MIPS, forward-masked lines, and suspend/wake handling.
- Important symbols: `irq_fwd_mask[]` blocks Linux ownership of forwarded lines; `affinity[]` stores chosen CPU per hwirq; `wake_mask[]` and a global syscore list support suspend.
- Core flow: chained handler reads `status & ~mask_cache` per word under lock and dispatches set bits. Mask/unmask operate via separate mask-set/mask-clear registers and per-CPU `mask_cache`.
- Affinity and wake: on SMP MIPS, `bcm7038_l1_set_affinity()` migrates an IRQ’s mask state between CPU banks. Under `CONFIG_PM_SLEEP`, wake masks are stored separately and restored using `syscore_ops` because this driver does not use generic-chip suspend hooks.
- DT/config: `brcm,int-fwd-mask` marks lines that remain forwarded, and such lines are rejected in `bcm7038_l1_map()`. Each CPU uses a separate MMIO window and parent IRQ.
- Risks/study notes: suspend/resume hack via global list is intentional technical debt; mapping rejects forwarded IRQs with `-EPERM`; partial per-CPU init is tolerated after CPU0 but requires careful reasoning about available interrupt delivery CPUs.
