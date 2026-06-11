# Research: sources/bpf-next/drivers/comedi/Kconfig

Source group: `group-001199-9c5811301b9e`
Grouped report: `Docs/researches/groups/group-001199-9c5811301b9e_research.md`

## `sources/bpf-next/drivers/comedi/Kconfig`
- Purpose: Kconfig surface for the Comedi subsystem, defining the core module, default async-buffer sizes, driver families, helper libraries, and unit tests.
- Important configuration: top-level `COMEDI`; buffer defaults `COMEDI_DEFAULT_BUF_SIZE_KB` and `COMEDI_DEFAULT_BUF_MAXSIZE_KB`; family menus for misc, ISA/PC104, PCI, PCMCIA, USB, plus helper tristates like `COMEDI_8254`, `COMEDI_8255`, `COMEDI_ISADMA`, `COMEDI_MITE`, `COMEDI_NI_TIO`.
- Dependency structure: many board drivers `select` shared helper modules; bus families gate whole groups (`PCI`, `PCMCIA`, `USB`, `HAS_IOPORT`, `HAS_DMA`, `ISA_DMA_API`, etc.).
- Integration role: build-time control plane consumed by `drivers/comedi/Makefile` and by runtime defaults exposed as module parameters in `comedi_fops.c`.
- Risks: large combinatorial option set makes dependency mistakes easy; several helper symbols are hidden tristates that appear only through `select`, so debugging missing functionality often requires tracing indirect selections.
- Study notes: map family menus first, then helper modules, then tests; module names are consistently documented in help text and are useful when matching runtime artifacts back to config symbols.
