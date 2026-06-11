# Research: sources/bpf-next/security/keys/sysctl.c

Source group: `group-004197-9e1b14e31595`
Grouped report: `Docs/researches/groups/group-004197-9e1b14e31595_research.md`

## `sources/bpf-next/security/keys/sysctl.c`
- Purpose: registers `/proc/sys/kernel/keys/*` tunables for quota and GC policy.
- Important symbols/config: `key_sysctls[]`, `init_security_keys_sysctls()`, gated `persistent_keyring_expiry` under `CONFIG_PERSISTENT_KEYRINGS`.
- Dependencies: global quota variables such as `key_quota_maxkeys`, `key_quota_maxbytes`, `key_gc_delay`, and `persistent_keyring_expiry`.
- Integration role: small configuration surface for runtime tuning of key subsystem resource limits and expiry behavior.
- Risks: this file is simple, but values directly affect quota/accounting behavior across the subsystem; permissive `0644` means root-controlled runtime changes can shift semantics without code changes.
- Study notes: use this alongside `persistent.c` and quota codepaths in `keyctl_chown_key()` / link operations to connect knobs to behavior.
