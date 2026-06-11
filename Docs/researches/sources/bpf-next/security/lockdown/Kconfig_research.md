# Research: sources/bpf-next/security/lockdown/Kconfig

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/lockdown/Kconfig`
Purpose: Kconfig for the lockdown LSM and default boot mode. Important symbols/config: `SECURITY_LOCKDOWN_LSM`, `SECURITY_LOCKDOWN_LSM_EARLY`, and the `LOCK_DOWN_KERNEL_FORCE_*` choice. Integration role: chooses whether lockdown exists, whether it initializes before other LSMs, and whether integrity/confidentiality lockdown is defaulted at boot. Risks/study notes: early-init option matters because some boot parameters are parsed before normal LSM init.
