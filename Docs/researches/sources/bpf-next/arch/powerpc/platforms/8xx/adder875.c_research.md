# Research: sources/bpf-next/arch/powerpc/platforms/8xx/adder875.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/8xx/adder875.c`
- Purpose/role: board support for the Analogue & Micro Adder MPC875, mostly CPM pin mux and common OF-device publishing.
- Key symbols/deps: `adder875_pins[]`, `init_ioports()`, `cpm_reset()`, `cpm1_set_pin()`, `cpm1_clk_setup()`, `define_machine(adder875)`.
- Risks/study notes: board functionality is pin-table driven; FEC1/FEC2 MII selection is done by direct CPM register clear.
