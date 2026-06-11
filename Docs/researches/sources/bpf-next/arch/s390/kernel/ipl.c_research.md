# Research: sources/bpf-next/arch/s390/kernel/ipl.c

Source group: `group-000868-343971c70d63`
Grouped report: `Docs/researches/groups/group-000868-343971c70d63_research.md`

## `sources/bpf-next/arch/s390/kernel/ipl.c`
Purpose: central s390 IPL/reIPL/dump/shutdown control implementation, including firmware-facing `diag308` wrappers, sysfs firmware trees, reboot/panic/halt policy, and secure/kexec IPL report helpers.

Important symbols/configuration: boot-preserved globals `ipl_block`, `ipl_block_valid`, `ipl_secure_flag`, certificate list addresses; `diag308()` and many IPL/reIPL/dump parameter-block pointers; shutdown model uses `struct shutdown_action` and `struct shutdown_trigger`; supported strings include `ipl`, `reipl`, `dump`, `dump_reipl`, `vmcmd`, `stop`; init entrypoints `setup_ipl()` and `s390_ipl_init()`.

Dependencies: heavy use of firmware and platform interfaces: `diag 0x308`, SCLP IPL info, EBCDIC helpers, `smp_call_ipl_cpu`, lowcore absolute storage, OS-info handoff, panic notifier chain, reboot hooks, secure boot reporting, optional `CONFIG_KEXEC_FILE` report builders.

Integration role: creates `/sys/firmware/ipl`, `/sys/firmware/reipl`, `/sys/firmware/dump`, `/sys/firmware/vmcmd`, and `/sys/firmware/shutdown_actions`; installs machine restart/halt/poweroff callbacks and panic notifier; publishes/exported `ipl_info`; preserves reIPL metadata for crash and reboot paths.

Risks: large macro-generated sysfs surface means validation behavior is spread across helper macros; many store handlers mutate in-memory parameter blocks directly, so callers must understand firmware field semantics; reIPL/dump behavior depends on machine type/facilities (`machine_is_vm`, `test_facility(141)`, `sclp.has_sipl_eckd`, dump availability); `panic()` on init failures makes sysfs setup mandatory.

Study notes: read in layers: `get_ipl_type`/`setup_ipl`, then `ipl_init`, then `reipl_*_init`, then `dump_*_init`, then shutdown triggers near the bottom. The `CONFIG_KEXEC_FILE` block builds an IPL report list/buffer used by kexec-file loaders elsewhere.
