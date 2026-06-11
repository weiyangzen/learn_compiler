# Research: sources/binutils-gdb/include/vms/eihvn.h

Source group: `group-000492-023ebf691a69`
Grouped report: `Docs/researches/groups/group-000492-023ebf691a69_research.md`

## `sources/binutils-gdb/include/vms/eihvn.h`
- Purpose: defines version/subsystem metadata structures for extended image headers.
- Important symbols: `struct vms_eihvn` exposes a 32-bit `subsystem_mask`; `struct vms_eihvn_subversion` stores `minor` and `major` as 16-bit byte arrays; `EIHVN__*_BIT` names subsystem bit positions.
- Integration role: likely associated with `version_array_off` in `eihd.h`, though that connection is only implied by naming.
- Risks/study notes: this file provides only bit indices, not masks; callers must shift explicitly and keep bit numbering stable.
