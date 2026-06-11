# Research: sources/bpf-next/security/tomoyo/load_policy.c

Source group: `group-004204-e49b963ebe4e`
Grouped report: `Docs/researches/groups/group-004204-e49b963ebe4e_research.md`

## `sources/bpf-next/security/tomoyo/load_policy.c`
- Purpose: optional boot-time userspace policy loader trigger when TOMOYO is configured to rely on an external loader rather than omitted-userspace mode.
- Important symbols/config: boot params `TOMOYO_loader=` and `TOMOYO_trigger=`, defaults from `CONFIG_SECURITY_TOMOYO_POLICY_LOADER` and `CONFIG_SECURITY_TOMOYO_ACTIVATION_TRIGGER`, and `tomoyo_load_policy()`.
- Dependencies: kernel path lookup, `call_usermodehelper()`, global `tomoyo_policy_loaded`, and `tomoyo_check_profile()` from `common.c`.
- Integration role: bridges early exec of a configured trigger program to running the userspace policy initializer, which then populates securityfs policy files.
- Risks: single-shot `done` flag means only the first trigger execution matters; if loader binary does not exist, TOMOYO explicitly stays inactive; activation depends on exact filename match against the trigger string.
- Study notes: small but operationally important. It explains how policy may appear absent until a specific boot-time exec path runs.
