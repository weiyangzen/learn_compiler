# Research: sources/bpf-next/drivers/soc/fujitsu/a64fx-diag.c

Source group: `group-003288-3fc48f2d066c`
Grouped report: `Docs/researches/groups/group-003288-3fc48f2d066c_research.md`

## `sources/bpf-next/drivers/soc/fujitsu/a64fx-diag.c`
- Purpose: ACPI platform driver that enables a BMC-triggered diagnostic interrupt on A64FX and converts it into an immediate panic/NMI panic.
- Important symbols/config: `struct a64fx_diag_priv`; handlers `a64fx_diag_handler_nmi()` and `a64fx_diag_handler_irq()`; MMSC offsets `BMC_DIAG_INTERRUPT_ENABLE/STATUS`; tries `request_nmi()` first, then falls back to `request_irq()`.
- Dependencies/integration: ACPI match `FUJI2007`, MMIO resource 0, IRQ index 1, and Linux IRQ/NMI APIs.
- Risks/study notes: intentionally fatal behavior on interrupt receipt. The fallback to regular IRQ keeps the same panic semantics. Clear/enable/disable helpers do read-modify-write on the BMC diagnostic registers.
