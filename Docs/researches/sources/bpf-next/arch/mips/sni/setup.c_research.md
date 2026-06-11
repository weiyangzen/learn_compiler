# Research: sources/bpf-next/arch/mips/sni/setup.c

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/sni/setup.c`
- Purpose/integration: early SNI platform selection/setup, console/display setup, reboot hooks, and PCI quirks.
- Key symbols/deps: exported `sni_brd_type`, `plat_mem_setup()` reading IDPROM board/cpu type, setting `system_type`, dispatching to `sni_a20r_init()` / `sni_pcit_init()` / `sni_rm200_init()` / `sni_pcimt_init()`, and wiring `_machine_restart` / `pm_power_off`.
- Risks/study notes: console selection under non-ARC firmware parses PROM env vars and distinguishes `ttyS` vs `ttySC`. The Cirrus PCI fixups patch VGA registers because firmware leaves RAM-size state wrong.
