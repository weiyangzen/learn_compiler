# Research: sources/bpf-next/arch/mips/mti-malta/malta-init.c

Source group: `group-000794-8bf78340021e`
Grouped report: `Docs/researches/groups/group-000794-8bf78340021e_research.md`

## `sources/bpf-next/arch/mips/mti-malta/malta-init.c`
- Purpose: Malta PROM/firmware early init and system-controller setup.
- Important symbols/config: detects core/system-controller revisions, maps controller register blocks, programs GT64120/Bonito/MSC PCI endianness and DMA windows, sets I/O port base, installs NMI/EJTAG vectors, initializes firmware cmdline/memory, configures early console from `modetty0`, probes CPC, and selects SMP ops.
- Dependencies/integration: depends on YAMON/firmware helpers, Malta hardware register macros, and generic MIPS exception/SMP setup.
- Risks/study notes: early hardware setup is branchy and controller-specific. The `switch` includes declarations inside the `case` block and manually loops forever on unknown controllers.
