# Research: sources/bpf-next/arch/mips/sibyte/swarm/platform.c

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/sibyte/swarm/platform.c`
- Purpose/integration: registers non-DT platform devices for SWARM-class SiByte boards: optional GenBus PATA and built-in MAC instances.
- Key symbols/deps: SWARM PATA resources/`pata_platform_info`, `swarm_pata_init()` reading GenBus mapping registers to determine whether IDE is enabled, macro-generated `sb1250-mac` devices 0..3, and `sb1250_device_init()` selecting device count from exported `soc_type`.
- Risks/study notes: PATA registration depends on runtime hardware decode registers and rejects mappings outside the GenBus physical window. MAC count selection is purely SoC-type based here.
