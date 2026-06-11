# Research: sources/bpf-next/security/selinux/include/policycap_names.h

Source group: `group-004200-b9ec141445a4`
Grouped report: `Docs/researches/groups/group-004200-b9ec141445a4_research.md`

## `sources/bpf-next/security/selinux/include/policycap_names.h`
- Purpose: defines the printable/policy-facing names for each policy capability enum slot.
- Important symbols: `selinux_policycap_names[__POLICYDB_CAP_MAX]`.
- Dependencies: `policycap.h`.
- Integration role: used by state reporting and likely policy parsing/display; `ima.c` serializes these names into measured SELinux state.
- Risks: must remain index-aligned with `policycap.h`; any new capability needs updates in both files.
- Study notes: this is the user-visible vocabulary for capability toggles, not just internal labels.
