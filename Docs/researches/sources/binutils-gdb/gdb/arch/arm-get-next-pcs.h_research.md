# Research: sources/binutils-gdb/gdb/arch/arm-get-next-pcs.h

Source group: `group-000280-956bd340a992`
Grouped report: `Docs/researches/groups/group-000280-956bd340a992_research.md`

## `sources/binutils-gdb/gdb/arch/arm-get-next-pcs.h`
- Purpose: interface and context object for ARM next-PC computation.
- Important symbols: `arm_get_next_pcs_ops`, `arm_get_next_pcs`, `arm_get_next_pcs_ctor`, `arm_get_next_pcs` context fields.
- Dependencies/integration: callers provide target-specific memory/state operations and optional PC fixup policy.
- Risks: function-pointer contract is low-level; inconsistent `byte_order`/`byte_order_for_code` or `is_thumb` behavior will invalidate all downstream stepping logic.
- Study notes: this header makes the step engine portable across GDB/gdbserver/Linux variants.
