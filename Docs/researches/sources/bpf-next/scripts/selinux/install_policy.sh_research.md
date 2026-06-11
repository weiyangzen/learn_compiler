# Research: sources/bpf-next/scripts/selinux/install_policy.sh

Source group: `group-004191-6596a60a354d`
Grouped report: `Docs/researches/groups/group-004191-6596a60a354d_research.md`

## `sources/bpf-next/scripts/selinux/install_policy.sh`
- Purpose: builds and installs a dummy SELinux policy tree into `/etc/selinux/dummy`, relabels filesystems, and sets the system to permissive dummy policy mode.
- Important symbols/configuration: hard root check via `id -u`; probes `setfiles`, `checkpolicy`, `selinuxenabled`; runs `mdp -m policy.conf file_contexts`; compiles `policy.$VERS`; rewrites `/etc/selinux/config`; writes `/.autorelabel`.
- Dependencies/integration: depends on `scripts/selinux/mdp/mdp`, `policycoreutils`, `checkpolicy`, `libselinux-utils`, and a system booted with SELinux disabled so relabeling can be done safely.
- Risks/study notes: destructive/admin-level script that overwrites SELinux config and relabel state, with backup only for existing `/etc/selinux/config`. Filesystem filter list is hardcoded and typo-sensitive; behavior is aimed at setup/testing, not safe incremental provisioning.
