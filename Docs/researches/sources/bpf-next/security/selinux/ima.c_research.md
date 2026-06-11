# Research: sources/bpf-next/security/selinux/ima.c

Source group: `group-004200-b9ec141445a4`
Grouped report: `Docs/researches/groups/group-004200-b9ec141445a4_research.md`

## `sources/bpf-next/security/selinux/ima.c`
- Purpose: measures SELinux runtime state and active policy data through the IMA subsystem.
- Important symbols: `selinux_ima_collect_state()`, `selinux_ima_measure_state_locked()`, `selinux_ima_measure_state()`.
- Dependencies: `security.h` for state/policy access, `policycap` names/state, `ima_measure_critical_data()`, and `security_read_state_kernel()` for policy export.
- Integration role: provides attestation/measurement coverage for SELinux configuration (`initialized`, `enforcing`, `checkreqprot`, policycaps) and a hash of the loaded policy after initialization.
- Risks: measurement only covers what this file serializes; policy measurement is skipped before initialization; buffer sizing depends on `__POLICYDB_CAP_MAX` and `selinux_policycap_names[]` staying aligned.
- Study notes: the locked variant requires `selinux_state.policy_mutex`; callers that already hold policy state locks should use it to avoid lock inversion.
