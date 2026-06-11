# Research: sources/bpf-next/arch/arm/mach-orion5x/irq.c

Source group: `group-000707-f50fa82d7bd1`
Grouped report: `Docs/researches/groups/group-000707-f50fa82d7bd1_research.md`

## `sources/bpf-next/arch/arm/mach-orion5x/irq.c`
Purpose: Orion5x IRQ controller hookup for legacy non-DT boot. Key symbols are `orion5x_legacy_handle_irq()`, `orion5x_init_irq()`, and the grouped GPIO IRQ array. Integration role: installs the primary IRQ handler, initializes the main interrupt controller, and exposes GPIO 0-31 through gpiolib. Risks/study: simple highest-set-bit dispatch means mask/cause register correctness is essential.
