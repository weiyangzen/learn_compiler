# Research: sources/bpf-next/fs/smb/Makefile

Source group: `group-003657-28d8fa5e6dc9`
Grouped report: `Docs/researches/groups/group-003657-28d8fa5e6dc9_research.md`

## `sources/bpf-next/fs/smb/Makefile`
- Purpose: top-level Kbuild dispatcher for SMB subdirectories.
- Important symbols/configuration: `common/` builds with `CONFIG_SMBFS`; `smbdirect/` with `CONFIG_SMBDIRECT`; `client/` with `CONFIG_CIFS`; `server/` with `CONFIG_SMB_SERVER`.
- Dependencies: Kconfig-selected symbols determine which subtrees are entered.
- Integration role: splits the SMB codebase into independently selectable build units while still allowing shared `common/` code.
- Risks: `common/` is tied to umbrella `CONFIG_SMBFS`, so client/server selections indirectly control shared code availability.
- Study notes: no per-object logic here; it is purely directory-level composition.
