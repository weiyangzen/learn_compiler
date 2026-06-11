# Research: sources/bpf-next/security/safesetid/Makefile

Source group: `group-004199-b46b64aa2374`
Grouped report: `Docs/researches/groups/group-004199-b46b64aa2374_research.md`

## `sources/bpf-next/security/safesetid/Makefile`
- Purpose: build definition for SafeSetID.
- Important symbols/config: `obj-$(CONFIG_SECURITY_SAFESETID) := safesetid.o`; composite object sources are `lsm.o` and `securityfs.o`.
- Dependencies/integration: ties the Kconfig switch to the runtime LSM implementation plus its `securityfs` control plane.
- Study notes: there is no separate module split here; policy enforcement and policy file interface are linked into one built object.
