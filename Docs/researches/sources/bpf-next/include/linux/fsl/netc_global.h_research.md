# Research: sources/bpf-next/include/linux/fsl/netc_global.h

Source group: `group-003758-9554b61eab0a`
Grouped report: `Docs/researches/groups/group-003758-9554b61eab0a_research.md`

## `sources/bpf-next/include/linux/fsl/netc_global.h`
Purpose: tiny NETC MMIO accessor wrapper.
Key symbols/config: `netc_read()` / `netc_write()` around `ioread32/iowrite32`.
Dependencies/integration: shared by NETC-family drivers wanting a common accessor abstraction.
Risks/study notes: no endianness abstraction beyond native 32-bit MMIO helpers.
