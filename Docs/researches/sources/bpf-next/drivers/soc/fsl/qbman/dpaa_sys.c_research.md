# Research: sources/bpf-next/drivers/soc/fsl/qbman/dpaa_sys.c

Source group: `group-003286-74b610b5932a`
Grouped report: `Docs/researches/groups/group-003286-74b610b5932a_research.md`

## `sources/bpf-next/drivers/soc/fsl/qbman/dpaa_sys.c`
- Purpose: shared helper for DPAA reserved-memory discovery and kexec-stable `reg` property injection.
- Important symbols: `qbman_init_private_mem()` looks up `memory-region` phandles or a fallback compatible node, extracts `reserved_mem` base/size, and if needed adds a synthetic `reg` property with 64-bit address/size cells.
- Dependencies/integration: used by `bman_ccsr.c` and likely companion QMan code to obtain immutable private-memory windows.
- Risks: mutates the device tree at runtime with `of_add_property()`; assumes a 4-cell `reg` encoding; if no `memory-region` and no fallback compatible exist, callers fail probe.
- Study notes: the explicit comment explains why the DMA API is not used: the reserved region may lack `struct page` backing.
