# Research: sources/binutils-gdb/gdb/MAINTAINERS

Source group: `group-000272-60f4a37a7f58`
Grouped report: `Docs/researches/groups/group-000272-60f4a37a7f58_research.md`

## `sources/binutils-gdb/gdb/MAINTAINERS`
Purpose: project governance and patch-routing metadata for GDB. It defines who can review, approve, commit, revert, and release changes, plus the trailer vocabulary (`Tested-By`, `Reviewed-By`, `Approved-By`, etc.) expected in commits.

Important symbols/configuration: the file encodes role classes (`Global Maintainers`, `Responsible Maintainers`, `Authorized Committers`, `Write After Approval`) and the “Obvious Fix Rule”. For architecture work, the relevant responsibility map is explicit: `aarch64` and `arm` list Luis Machado and Thiago Jung Bauermann; `FreeBSD` host/native lists John Baldwin; `GNU/Linux m68k` and other host/native areas are separately owned. It also notes `gdb_mbuild.sh` as the script to rebuild all listed targets.

Dependencies/integration role: this is not build-consumed code, but it is operationally important for any patch touching the AArch32/AArch64/Linux/FreeBSD files in this work item because it tells contributors who should review ABI, native, and target-dependent changes.

Risks: stale maintainer/contact data or outdated target status can misroute reviews and slow fixes. The file mixes policy with a very large roster, so it is easy to miss area ownership boundaries.

Study notes: treat this as process documentation, especially for target-specific changes. The architecture/OS split is important: ISA maintainers own `*-tdep.c`; native maintainers own ptrace/shared-library/ABI glue; host maintainers own cross-build health.
