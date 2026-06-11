# Research: sources/bpf-next/security/ipe/policy.c

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/ipe/policy.c`
- Purpose: owns `ipe_policy` object lifecycle, PKCS7 verification, policy activation, and in-place policy updates.
- Important symbols: `DEFINE_MUTEX(ipe_policy_lock)`; `ver_to_u64()` for monotonic version comparisons; `ipe_free_policy()`; `set_pkcs7_data()` callback used by PKCS7 verification; `ipe_new_policy()`, `ipe_update_policy()`, `ipe_set_active_pol()`.
- Dependencies/config: verification subsystem (`verify_pkcs7_signature()`), optional secondary/platform keyring verification, RCU for active-policy swaps, and parser/fs/audit code.
- Integration role: control-plane core for new policy creation, signed policy validation, and active-policy replacement.
- Risks/study notes: unsigned policies store a duplicated plaintext string while signed policies point `text` into verified PKCS7 payload memory; update requires same policy name and strictly increasing version.
