# Research: sources/bpf-next/arch/mips/sgi-ip27/ip27-berr.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip27/ip27-berr.c`
- Purpose: IP27 Hub bus-error trap handler and setup.
- Key symbols: `dump_hub_information()`, `ip27_be_handler()`, `ip27_be_init()`.
- Dependencies/integration: reads local Hub PI error registers, prints register/TLB state, installs via `mips_set_be_handler()`, and programs Hub error masking/checking registers during init.
- Risks/study notes: except for fixup cases, the handler never recovers; it prints diagnostics then spins. This is intentionally minimal compared with IP28.
