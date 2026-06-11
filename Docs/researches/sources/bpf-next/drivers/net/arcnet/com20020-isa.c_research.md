# Research: sources/bpf-next/drivers/net/arcnet/com20020-isa.c

Source group: `group-002351-f113dbe56b93`
Grouped report: `Docs/researches/groups/group-002351-f113dbe56b93_research.md`

## `sources/bpf-next/drivers/net/arcnet/com20020-isa.c`
- **Purpose:** ISA bus driver for COM20020 ARCNET cards.
- **Important symbols/configuration:** `com20020isa_probe()`; module params `node`, `io`, `irq`, `device`, `timeout`, `backplane`, `clockp`, `clockm`; boot param `com20020=`.
- **Dependencies:** IO port reservation, optional IRQ autoprobe, shared COM20020 helpers from `com20020.h`, ARCNET core device allocation.
- **Integration role:** Allocates one ARCNET netdevice, installs `com20020_netdev_ops`, populates hardware tuning fields in `arcnet_local`, and defers most chipset-specific setup to `com20020_found()`.
- **Risks:** No full autoprobe for base address; users must supply I/O base. IRQ autoprobing is timing-sensitive legacy logic. Cleanup is manual/global with single `my_dev`.
- **Study notes:** This file is mostly bus glue around the shared COM20020 implementation, not the actual chipset state machine.
