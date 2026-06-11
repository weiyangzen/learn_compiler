# Research: sources/binutils-gdb/gdb/or1k-tdep.h

Source group: `group-000335-00fc19d11f52`
Grouped report: `Docs/researches/groups/group-000335-00fc19d11f52_research.md`

## `sources/binutils-gdb/gdb/or1k-tdep.h`
Purpose: shared OpenRISC architectural constants and exported helpers. Important symbols/configuration: register numbers, ABI constants (`OR1K_STACK_ALIGN`, `OR1K_FRAME_RED_ZONE_SIZE`, instruction size), CGEN remap setup, and `or1k_software_single_step`. Dependencies/integration: included by Linux/native and generic OR1K support; register numbering is the central contract for regcache, unwinding, and ABI code. Risks/study notes: macro values are effectively ABI constants inside GDB; any mismatch with kernel/tdesc/regset layouts will cascade.
