# Research: sources/bpf-next/arch/powerpc/platforms/powernv/opal-nvram.c

Source group: `group-000847-40d65bb474c9`
Grouped report: `Docs/researches/groups/group-000847-40d65bb474c9_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-nvram.c`
- Purpose: wires OPAL NVRAM services into the platform `ppc_md` nvram hooks and initializes partition scanning.
- Important symbols/config: `opal_nvram_read()`, `opal_nvram_write()`, `opal_nvram_size()`, `nvram_size`, initcall `opal_nvram_init_log_partitions()`.
- Dependencies: OPAL NVRAM read/write APIs, DT node `"ibm,opal-nvram"` with `#bytes`, generic NVRAM partition helpers.
- Integration role: provides persistent storage access for platform consumers and sets up oops/log partitions.
- Risks: write path can busy-wait/sleep repeatedly and conditionally polls events; errors collapse to `-EIO`, losing OPAL-specific detail.
- Study notes: panic-path safety is explicit: busy retries use `mdelay()` when interrupts are off.
