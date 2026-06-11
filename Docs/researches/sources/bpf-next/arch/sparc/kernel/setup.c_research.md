# Research: sources/bpf-next/arch/sparc/kernel/setup.c

Source group: `group-000891-24f7d28d158f`
Grouped report: `Docs/researches/groups/group-000891-24f7d28d158f_research.md`

## `sources/bpf-next/arch/sparc/kernel/setup.c`
- Purpose: common sysctl registration for SPARC kernel controls.
- Important symbols: `sparc_sysctl_table`, `init_sparc_sysctls()`.
- Key behavior: exposes `kernel/reboot-cmd`, `kernel/stop-a`, `kernel/scons-poweroff`, and `kernel/tsb-ratio` (`CONFIG_SPARC64` only).
- Dependencies/integration: backed by globals from setup/reboot code such as `reboot_command`, `stop_a_enabled`, `scons_pwroff`, and `sysctl_tsb_ratio`.
- Risks/study notes: these sysctls directly mutate low-level boot/reboot behavior, so they are operational rather than purely informational.
