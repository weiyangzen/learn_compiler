# Research: sources/bpf-next/arch/mips/sgi-ip32/ip32-berr.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip32/ip32-berr.c`
- Purpose: simple IP32 bus-error handler registration.
- Key symbols: `ip32_be_handler()`, `ip32_be_init()`.
- Dependencies/integration: installed through `board_be_init` from `ip32-setup.c`; on non-fixup faults it dumps registers/TLBs and then spins.
- Risks/study notes: this is intentionally minimal and largely fatal. There is no speculative/DMA error filtering as seen on IP28.
