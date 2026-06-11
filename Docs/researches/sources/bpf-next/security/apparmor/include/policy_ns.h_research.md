# Research: sources/bpf-next/security/apparmor/include/policy_ns.h

Source group: `group-004192-4b5023ca03d6`
Grouped report: `Docs/researches/groups/group-004192-4b5023ca03d6_research.md`

## `sources/bpf-next/security/apparmor/include/policy_ns.h`
Purpose: namespace data model and namespace-management API.

Important symbols/configuration: `struct aa_ns` holds profile tree, labelset, revision/waitqueue, rawdata list, dentries, and accounting; helpers expose namespace visibility/naming and refcounting via the unconfined profile.

Dependencies/integration: apparmorfs, label visibility, attachment lookup, and policy replacement all pivot around namespaces.

Risks: namespace refs are implicit through `unconfined`; lock ordering across parent/child namespaces matters and is visible in filesystem code.

Study notes: namespace visibility is hierarchical; `revision` is both notification state and part of raw-data naming.
