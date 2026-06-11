# Research: sources/bpf-next/arch/mips/rb532/prom.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/rb532/prom.c`
- Purpose: PROM-side command-line parsing and RAM registration for RouterBoard 500.
- Key symbols: exported `idt_cpu_freq`, `prom_setup_cmdline()`, `prom_init()`, tag helpers `match_tag()` / `tag2ul()`, `ddr_reg[]`.
- Dependencies/integration: parses firmware argv for CPU frequency and board type, updates `mips_machtype`, merges firmware args into `arcs_cmdline`, maps the DDR register block, and adds RAM to memblock.
- Risks/study notes: the memory calculation uses the addresses of fields inside the mapped `struct ddr_ram` (`&ddr->ddrbase`, `&ddr->ddrmask`) rather than visibly reading register contents; that is a strong study point to verify against the struct definition and hardware ABI. Failure to map DDR only logs and returns.
