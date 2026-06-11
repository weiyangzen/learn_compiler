# Research: sources/bpf-next/security/apparmor/include/mount.h

Source group: `group-004192-4b5023ca03d6`
Grouped report: `Docs/researches/groups/group-004192-4b5023ca03d6_research.md`

## `sources/bpf-next/security/apparmor/include/mount.h`
Purpose: public API for mount-related mediation.

Important symbols/configuration: mount permission bits (`AA_MAY_PIVOTROOT`, `AA_MAY_MOUNT`, `AA_MAY_UMOUNT`) and prototypes for remount/bind/move/new mount, umount, and pivot-root checks.

Dependencies/integration: consumed by LSM mount hooks and policy code.

Risks: `AA_AUDIT_DATA` and `AA_MNT_CONT_MATCH` share the same bit value in this header, so callers must interpret them contextually.

Study notes: implementation is not shown here, only the ABI surface.
