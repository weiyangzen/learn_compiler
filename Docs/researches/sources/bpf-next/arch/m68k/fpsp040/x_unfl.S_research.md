# Research: sources/bpf-next/arch/m68k/fpsp040/x_unfl.S

Source group: `group-000756-3aebb99b2787`
Grouped report: `Docs/researches/groups/group-000756-3aebb99b2787_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/x_unfl.S`
Implements underflow handling: pick rounding precision (`g_rndpr`), denormalize via `denorm`, round via `round`, store via `store`, and then deliver `real_unfl`, `real_inex`, or normal completion. It depends on `denorm`, `round`, `g_opcls`, `g_dfmtou`, `b1238_fix`, and the E1/E3 temporary operand slots; the subtle part is the precision override for `fsgldiv`/`fsglmul` and the post-round exponent decrement for opclass-3 single/double denormals.
