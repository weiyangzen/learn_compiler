# Research: sources/bpf-next/security/apparmor/include/path.h

Source group: `group-004192-4b5023ca03d6`
Grouped report: `Docs/researches/groups/group-004192-4b5023ca03d6_research.md`

## `sources/bpf-next/security/apparmor/include/path.h`
Purpose: path rendering API and path-flag definitions used during mediation.

Important symbols/configuration: `enum path_flags` controls disconnected/deleted/chroot behavior; `aa_path_name()` returns a mediated pathname into a shared buffer; `aa_get_buffer()`/`aa_put_buffer()` manage temporary path buffers.

Dependencies/integration: core dependency of file and exec-transition mediation.

Risks: many decisions hinge on path rendering flags, especially deleted/disconnected-path handling.

Study notes: callers frequently combine profile-specific `path_flags` with per-operation flags.
