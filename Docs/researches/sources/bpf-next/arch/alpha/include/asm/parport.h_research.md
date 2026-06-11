# Research: sources/bpf-next/arch/alpha/include/asm/parport.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/parport.h`
Purpose: parport discovery glue, mapping non-PCI probing to ISA probing. Key symbols: `parport_pc_find_nonpci_ports()`. Role: trivial arch adaptation for `parport_pc`. Risks/study: no Alpha-specific probing logic beyond reusing ISA path.
