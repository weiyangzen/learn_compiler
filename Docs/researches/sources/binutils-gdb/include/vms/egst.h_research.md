# Research: sources/binutils-gdb/include/vms/egst.h

Source group: `group-000492-023ebf691a69`
Grouped report: `Docs/researches/groups/group-000492-023ebf691a69_research.md`

## `sources/binutils-gdb/include/vms/egst.h`
- Purpose: declares the external layout of an Extended Global Symbol Definition variant used for GST-style symbol records.
- Important symbols: `struct vms_egst` embeds `struct vms_egsy header`, then stores `value`, two linkage-pair-like fields `lp_1`/`lp_2`, `psindx`, and a length-prefixed fixed-capacity name.
- Dependencies: requires `struct vms_egsy` from `egsy.h`, but this header does not include it; build correctness depends on include order or umbrella headers.
- Integration role: likely one concrete EGSD/EGST payload used by BFD VMS readers when materializing symbol table records.
- Risks/study notes: the `namlng` + `name[31]` convention implies variable logical length inside a fixed ABI slot; consumers must not assume NUL termination.
