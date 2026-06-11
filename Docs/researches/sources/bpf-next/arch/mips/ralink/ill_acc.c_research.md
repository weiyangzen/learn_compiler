# Research: sources/bpf-next/arch/mips/ralink/ill_acc.c

Source group: `group-000796-817565307148`
Grouped report: `Docs/researches/groups/group-000796-817565307148_research.md`

## `sources/bpf-next/arch/mips/ralink/ill_acc.c`
Purpose: handler for Ralink memory-controller illegal-access interrupts. Key symbols: bitfield decode macros, `ill_acc_irq_handler()`, human-readable `ill_acc_ids[]`, and `ill_acc_of_setup()`. Dependencies: MEMC register helpers `rt_memc_*`, OF node lookup for `"ralink,rt3050-memc"`, and IRQ APIs. Integration role: optional early boot diagnostic that logs illegal accesses and clears status. Risks/study notes: explicitly disabled on RT5350 because it “breaks”; it holds a device reference via `of_find_device_by_node()` and only drops it on failure.
