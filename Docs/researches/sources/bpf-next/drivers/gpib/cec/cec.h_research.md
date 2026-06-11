# Research: sources/bpf-next/drivers/gpib/cec/cec.h

Source group: `group-001304-ca21238ba8ae`
Grouped report: `Docs/researches/groups/group-001304-ca21238ba8ae_research.md`

## `sources/bpf-next/drivers/gpib/cec/cec.h`
Purpose: private header for the CEC PCI GPIB driver.

Important symbols: `struct cec_priv` embeds `nec7210_priv`, tracks the `pci_dev`, PLX9052 I/O base, and IRQ; `cec_reg_offset` defines one-byte spacing between consecutive NEC7210 registers.

Dependencies/integration: depends on `nec7210.h`, `gpibP.h`, and `plx9050.h`, indicating this driver is another NEC7210-based implementation behind a PLX bridge.

Risks/study notes: only structure/layout information is visible; attach/reset/interrupt logic is outside the provided subset.
