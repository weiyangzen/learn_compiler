# Research: sources/bpf-next/security/selinux/ss/services.c

Source group: `group-004202-20c0a02947de`
Grouped report: `Docs/researches/groups/group-004202-20c0a02947de_research.md`

## `sources/bpf-next/security/selinux/ss/services.c`
Purpose: SELinux security server logic: class/permission mapping, AV computation, SID/context translation, policy load/commit, boolean updates, object-context lookup, audit rule handling, policy export, and several MLS/NetLabel helpers.

Important symbols/configuration: `selinux_set_mapping()` builds kernel-to-policy class/perm maps; `context_struct_compute_av()` is the main TE/constraint/role/bounds decision engine; `security_compute_av()`/`security_compute_av_user()` are public access-vector entry points; `security_compute_sid()` drives transition/member/change SID computation; `security_load_policy()`, `selinux_policy_commit()`, and `selinux_policy_cancel()` implement reload lifecycle; `ocontext_to_sid()` lazily materializes SIDs for non-initial object contexts; boolean and policycap helpers update live policy state. `reject_unknown`/`allow_unknown`, permissive map, neveraudit map, and policycaps materially alter behavior.

Dependencies: central consumer of `policydb`, `sidtab`, conditional policy, MLS, AVC, audit, NetLabel, XFRM, and SELinux global state/RCU infrastructure. Reads structures prepared by `policydb.c` and uses conversion support from `sidtab.c`.

Integration role: this is the runtime bridge from loaded policy to every SELinux decision path. It also orchestrates safe policy replacement and SID table conversion across reloads.

Risks: concurrency is subtle. Many functions rely on RCU plus retry-on-`-ESTALE` when sidtabs freeze or convert. Mapping from kernel class IDs to policy IDs can allow or deny unknowns based on policy flags. Audit/error paths intentionally differ between enforcing and permissive modes. Bounds masking can silently drop permissions unless audited. Policy reload copies only conditional subsets for boolean flips, so ownership/lifetime must stay exact.

Study notes: read in layers: `selinux_set_mapping()`, then `security_compute_av()`, then `security_compute_sid()`, then policy reload functions. `context_struct_to_string()` and `string_to_context_struct()` are the core human/binary translation helpers used widely across audit and conversion paths.
