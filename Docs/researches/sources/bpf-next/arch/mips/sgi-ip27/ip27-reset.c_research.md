# Research: sources/bpf-next/arch/mips/sgi-ip27/ip27-reset.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip27/ip27-reset.c`
- Purpose: restart/halt/poweroff hook installation for IP27.
- Key symbols: `ip27_machine_restart()`, `ip27_machine_halt()`, `ip27_machine_power_off()`, `ip27_reboot_setup()`.
- Dependencies/integration: uses Hub reset registers, PROM operation registers, and `smp_send_stop()` under `CONFIG_SMP`.
- Risks/study notes: poweroff is a stub that spins forever. Restart uses local reset instead of a richer firmware reboot path in the active build path.
