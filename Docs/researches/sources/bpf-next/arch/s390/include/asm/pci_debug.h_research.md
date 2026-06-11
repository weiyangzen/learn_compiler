# Research: sources/bpf-next/arch/s390/include/asm/pci_debug.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/pci_debug.h`
Thin debug wrapper around `asm/debug.h`. `zpci_dbg()` emits formatted events, `zpci_err()` truncates text into a 16-byte buffer before logging, and hex dump helpers send raw events. Integration is with zPCI diagnostics; notable risk is deliberate truncation in `zpci_err()` which can hide detail.
