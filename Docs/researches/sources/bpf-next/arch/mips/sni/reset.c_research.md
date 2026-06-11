# Research: sources/bpf-next/arch/mips/sni/reset.c

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/sni/reset.c`
- Purpose/integration: reboot/poweroff implementation for SNI machines.
- Key symbols/deps: `kb_wait()`, `sni_machine_restart()` repeatedly pulsing keyboard-controller port `0x64` with `0xfe`, and `sni_machine_power_off()` writing `PCIMT_CSWCSM`.
- Risks/study notes: restart is an infinite retry loop with local IRQs disabled; fallback behavior is effectively “keep trying forever”.
