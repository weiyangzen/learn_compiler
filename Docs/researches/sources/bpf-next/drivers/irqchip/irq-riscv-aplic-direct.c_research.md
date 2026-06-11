# Research: sources/bpf-next/drivers/irqchip/irq-riscv-aplic-direct.c

Source group: `group-002061-fd08865ecdb5`
Grouped report: `Docs/researches/groups/group-002061-fd08865ecdb5_research.md`

## `sources/bpf-next/drivers/irqchip/irq-riscv-aplic-direct.c`
- Purpose: RISC-V APLIC direct-mode backend, delivering APLIC interrupts directly to per-hart IDC files instead of forwarding as MSIs.
- Important symbols: `struct aplic_direct` wraps common `aplic_priv` plus irqdomain and target CPU mask; `aplic_direct_set_affinity()` rewrites APLIC target registers with IDC hart index; `aplic_direct_handle_irq()` loops over `CLAIMI`; `aplic_idc_set_delivery()` manages IDC threshold/delivery bits.
- Dependencies/config: shared helpers from `irq-riscv-aplic-main.h`, per-CPU `aplic_idc`, parent external interrupt from `riscv-intc`, CPU hotplug callbacks, and OF/ACPI hart parsing.
- Integration role: after `aplic_setup_priv()`, it associates each IDC with a CPU/hart, installs a chained handler on the parent external interrupt, initializes APLIC global state, and creates a linear irqdomain for APLIC sources.
- Risks: only CPUs with valid IDC parent wiring enter `lmask`; affinity falls back within that mask only; setup partly succeeds even if some IDCs are missing; direct mode depends on a single shared `aplic_direct_parent_irq`.
- Study notes: this file is the “delivery backend” for the APLIC core; compare with the MSI backend to see which logic is shared vs mode-specific.
