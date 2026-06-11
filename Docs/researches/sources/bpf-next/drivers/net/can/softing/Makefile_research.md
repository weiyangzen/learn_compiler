# Research: sources/bpf-next/drivers/net/can/softing/Makefile

Source group: `group-002359-c46c016093a9`
Grouped report: `Docs/researches/groups/group-002359-c46c016093a9_research.md`

## `sources/bpf-next/drivers/net/can/softing/Makefile`
- Build rules for Softing support: `softing.o` aggregates `softing_main.o` and `softing_fw.o`; `softing_cs.o` is a separate frontend gated by `CONFIG_CAN_SOFTING_CS`.
- Risks/study notes: firmware loading/runtime logic and PCMCIA enumeration are intentionally decoupled.
