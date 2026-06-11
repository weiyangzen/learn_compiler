# Research: sources/bpf-next/drivers/net/ethernet/8390/Makefile

Source group: `group-002379-546e4faf0e47`
Grouped report: `Docs/researches/groups/group-002379-546e4faf0e47_research.md`

## `sources/bpf-next/drivers/net/ethernet/8390/Makefile`
Purpose: build wiring for the 8390 family.

Important symbols/configuration:
- Selects wrapper object per board: e.g. `ne.o 8390p.o` for `CONFIG_NE2000`, `ne2k-pci.o 8390.o` for `CONFIG_NE2K_PCI`, `apne.o 8390.o`, `stnic.o 8390.o`.
- Some drivers are standalone and do not link `8390.o` separately because they include `lib8390.c` themselves (`ax88796.o`, `hydra.o`, `mac8390.o`, `mcf8390.o`, `etherh.o`).

Dependencies:
- Kconfig symbols from the same directory.

Integration role:
- Reveals two integration styles in this subsystem:
  - shared exported wrapper object (`8390.o`/`8390p.o`)
  - private instantiation of `lib8390.c` inside a board driver.

Risks:
- The mixed inclusion/export model increases maintenance burden; core changes must remain compatible with both usage patterns.

Study notes:
- This file is the quickest way to see which boards use delayed I/O core vs direct/private core inclusion.
