# Research: sources/bpf-next/security/selinux/ss/mls.c

Source group: `group-004201-f1794c1a1fed`
Grouped report: `Docs/researches/groups/group-004201-f1794c1a1fed_research.md`

## `sources/bpf-next/security/selinux/ss/mls.c`
Purpose: implements multi-level security policy logic: context-string encoding/decoding, validity checks, range conversions, transition/default-range computation, user-range setup, and NetLabel MLS import/export.

Important symbols/configuration: `mls_compute_context_len()` and `mls_sid_to_context()` serialize MLS levels/categories; `mls_context_to_sid()` parses MLS suffixes, supports default SID fallback when no MLS field exists, and expands category ranges; `mls_compute_sid()` applies range transition rules or class default-range policy; NetLabel helpers map low MLS level/category to packet labels when enabled.

Dependencies/integration: depends on `sidtab`, `policydb`, `services`, `ebitmap`, and NetLabel; this is the MLS-specific half of SID<->context conversion and label derivation used by the security server.

Risks/study notes: parsing mutates the input string in place; many paths assume policy read locking around sidtab/policy access; category range expansion can allocate many bits; `mls_setup_user_range()` has nuanced dominance/between logic that is easy to get wrong during changes.
