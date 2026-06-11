# Research: sources/bpf-next/drivers/irqchip/irq-riscv-intc.c

Source group: `group-002061-fd08865ecdb5`
Grouped report: `Docs/researches/groups/group-002061-fd08865ecdb5_research.md`

## `sources/bpf-next/drivers/irqchip/irq-riscv-intc.c`
- Purpose: Root RISC-V local interrupt controller for per-hart interrupts, with DT and ACPI initialization and optional Andes custom local interrupt range.
- Important symbols: `riscv_intc_irq()` dispatches `regs->cause`; `riscv_intc_aia_irq()` drains `CSR_TOPI` when AIA is available; `riscv_intc_irq_mask/unmask()` manipulate `CSR_IE/IEH`; `riscv_intc_domain_alloc()` validates standard vs custom hwirq ranges.
- Dependencies/config: root irqdomain, `set_handle_irq()`, RISC-V ISA AIA detection, Andes CSR support, ACPI MADT RINTC helpers and exported lookup functions for APLIC/IMSIC.
- Integration role: this is the parent local interrupt domain that chained controllers like IMSIC and APLIC direct mode attach to via `RV_IRQ_EXT`.
- Risks: only the boot CPU’s INTC node actually creates the domain; non-boot CPU nodes are merely marked initialized; custom Andes interrupts start at `ANDES_SLI_CAUSE_BASE`, so masking rules differ above that threshold.
- Study notes: on AIA systems the root handler switches from `cause` decoding to `TOPI` draining, which changes how local interrupts are consumed.
