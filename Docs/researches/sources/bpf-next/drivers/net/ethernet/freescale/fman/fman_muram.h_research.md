# Research: sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_muram.h

Source group: `group-002455-b82651605af1`
Grouped report: `Docs/researches/groups/group-002455-b82651605af1_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_muram.h`
Public MURAM allocator header.

Important symbols/configuration:
- Opaque `struct muram_info`.
- Declares init, alloc, free, and offset-to-vbase conversion helpers.
- Defines `FM_MURAM_INVALID_ALLOCATION` as `-1`.

Dependencies/integration:
- Consumed by FMan core and any code needing to convert between hardware offsets and CPU virtual addresses.

Study notes:
- This API intentionally exposes offsets instead of raw pointers as the primary allocation handle, matching how FMan hardware registers reference MURAM.
