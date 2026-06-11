# Research: sources/bpf-next/arch/powerpc/sysdev/mmio_nvram.c

Source group: `group-000853-d2817b39254f`
Grouped report: `Docs/researches/groups/group-000853-d2817b39254f_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/mmio_nvram.c`
- Purpose: MMIO-backed NVRAM implementation that plugs into `ppc_md` NVRAM callbacks.
- Key symbols/config: global mapping state (`mmio_nvram_start`, `mmio_nvram_len`), locked byte/block read/write helpers, `mmio_nvram_get_size()`, and `mmio_nvram_init()`.
- Dependencies/integration/risks: DT lookup uses node type/compatible `"nvram"` and `of_address_to_resource()`; there is no teardown path, and access is serialized with a single spinlock around raw MMIO copies.
