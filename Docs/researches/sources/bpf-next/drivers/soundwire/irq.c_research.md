# Research: sources/bpf-next/drivers/soundwire/irq.c

Source group: `group-003298-371fe6ed51af`
Grouped report: `Docs/researches/groups/group-003298-371fe6ed51af_research.md`

## `sources/bpf-next/drivers/soundwire/irq.c`
- Purpose: generic SoundWire IRQ-domain support for mapping per-slave interrupt lines into Linux IRQs.
- Important symbols/config:
  - `sdw_irq_create()` creates a linear IRQ domain sized by `SDW_FW_MAX_DEVICES`.
  - `sdw_irq_map()` binds the bus-provided `irq_chip`, marks nested threaded IRQs, and disables probing.
  - `sdw_irq_create_mapping()` creates a mapping for `slave->index` and registers automatic disposal with devres.
- Dependencies/integration:
  - Requires `bus->irq_chip` and `bus->domain`; intended for bus implementations that expose nested IRQs per peripheral.
- Risks:
  - Mapping uses `slave->index`, so upstream correctness of index assignment is essential.
  - Domain creation failure is fatal for IRQ exposure but not described further here.
- Study notes: thin infrastructure file; useful when tracing how peripheral alert/status can become Linux IRQs.
