# Research: sources/bpf-next/arch/mips/sgi-ip22/ip22-mc.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip22/ip22-mc.c`
- Purpose: SGI memory-controller initialization, error-control setup, GIO arbitration configuration, and memory-bank probing.
- Key symbols: exported `sgimc`, `probe_memory()`, `sgimc_init()`, `prom_cleanup()` for IP28.
- Dependencies/integration: ioremaps the MC, configures watchdog/parity/write-buffer/divider/GIO arbitration registers, and adds RAM via memblock on platforms where PROM does not provide all memory.
- Risks/study notes: the file contains substantial hardware magic and explicit ordering requirements; the comment warns `sgihpc_init()` must run before `sgimc_init()`. Non-IP28 parity settings are enabled aggressively.
