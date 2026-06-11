# Research: sources/bpf-next/security/selinux/xfrm.c

Source group: `group-004202-20c0a02947de`
Grouped report: `Docs/researches/groups/group-004202-20c0a02947de_research.md`

## `sources/bpf-next/security/selinux/xfrm.c`
Purpose: SELinux integration for IPsec/XFRM security contexts, including allocation, cloning/freeing, policy/state authorization, and packet SID extraction.

Important symbols/configuration: `selinux_xfrm_alloc_user()` validates an LSM/SELinux XFRM context string, converts it to a SID, and checks `ASSOCIATION__SETCONTEXT`; `selinux_xfrm_policy_lookup()`, `selinux_xfrm_state_pol_flow_match()`, `selinux_xfrm_sock_rcv_skb()`, and `selinux_xfrm_postroute_last()` enforce labeled/unlabeled traffic rules; `selinux_xfrm_skb_sid_ingress()` and `selinux_xfrm_skb_sid_egress()` derive peer/session SIDs. Global `selinux_xfrm_refcount` tracks labeled XFRM objects.

Dependencies: XFRM networking types, SELinux AVC, `security_context_to_sid()`, `security_sid_to_context()`, and object-security helpers.

Integration role: network/IPsec boundary for SELinux labels. It translates policy contexts to transport-layer security labels and enforces association permissions during packet processing and SA/policy management.

Risks: strict dependence on `ctx_doi == XFRM_SC_DOI_LSM` and `ctx_alg == XFRM_SC_ALG_SELINUX`; malformed or oversized user contexts are rejected early. Ingress path can fail if multiple stacked SAs carry inconsistent SIDs. Unlabeled traffic is explicitly checked rather than implicitly allowed.

Study notes: follow the lifecycle: allocate user-provided context, attach to policy/state, authorize flow/policy match, then extract peer SIDs on ingress/egress. The file is largely policy-enforcement glue, not policy storage.
