# Research: sources/bpf-next/arch/powerpc/boot/treeboot-currituck.c

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/treeboot-currituck.c`
Purpose: Currituck treeboot path. Key symbols: DDR-rank memory probe, `ibm_currituck_fixups()` editing PCI `dma-ranges`, `fdt_set_boot_cpuid_phys()`. Dependencies: DCR helpers, `libfdt`, 44x reset helper. Role: sizes RAM from controller state, fixes `/memory`, and updates each PCI node’s `dma-ranges` limit to match actual RAM. Risks/study: assumes a 7-cell `dma-ranges` layout and logs-but-continues if retrieval fails.
