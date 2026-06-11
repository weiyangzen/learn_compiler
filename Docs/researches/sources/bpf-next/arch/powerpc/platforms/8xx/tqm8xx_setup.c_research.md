# Research: sources/bpf-next/arch/powerpc/platforms/8xx/tqm8xx_setup.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/8xx/tqm8xx_setup.c`
- Purpose/role: TQM8xx board-family setup using CPM pin configuration and a DT alias check to decide whether FEC pins need enabling.
- Key symbols/deps: `tqm8xx_pins[]`, `tqm8xx_fec_pins[]`, `init_ioports()`, `of_find_property(..., "ethernet1", ...)`, `cpm_reset()`.
- Risks/study notes: interesting DT-driven hardware decision: presence of the `ethernet1` alias controls whether extra FEC pins are muxed.
