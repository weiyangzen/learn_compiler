# Research: sources/binutils-gdb/gas/config/te-csky_abiv2.h

Source group: `group-000206-b8428cad499d`
Grouped report: `Docs/researches/groups/group-000206-b8428cad499d_research.md`

## `sources/binutils-gdb/gas/config/te-csky_abiv2.h`
C-SKY ABIV2 bare-metal environment: defines `INCLUDE_BRANCH_STUB`, includes `obj-format.h`, and sets `_CSKY_ABI 2`. This is slightly more consequential than the v1 headers because branch-stub inclusion can affect long-branch handling and emitted helper code. Risk is hidden feature activation via a simple macro.
