# Research: sources/bpf-next/arch/mips/sibyte/sb1250/setup.c

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/sibyte/sb1250/setup.c`
- Purpose/integration: decodes SiByte SoC revision data, exports global SoC identity/clock info, and enforces stepping-specific workaround configuration at early boot.
- Key symbols/deps: globals `soc_type`, `soc_pass`, `periph_rev`, `zbbus_mhz`; helpers `setup_bcm1250()`, `setup_bcm112x()`, `sys_rev_decode()`, `sb1250_m3_workaround_needed()`; `sb1250_setup()` reads `A_SCD_SYSTEM_REVISION` and `A_SCD_SYSTEM_CFG`, computes bus MHz from PLL divider, and may `machine_restart(NULL)` on unknown or unsafe combinations.
- Risks/study notes: this file hard-fails boot for unrecognized revisions or missing workaround configs, so it is part policy gate, not just reporting. `zbbus_mhz` is consumed elsewhere, including profiling code.
