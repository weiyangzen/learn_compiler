# Research: sources/binutils-gdb/sim/mips/mdmx.c

Source group: `group-000629-fb4d28630d47`
Grouped report: `Docs/researches/groups/group-000629-fb4d28630d47_research.md`

## `sources/binutils-gdb/sim/mips/mdmx.c`
Implements the MIPS MDMX ASE: packed vector arithmetic/logical ops, condition-code updates, pick/shuffle ops, accumulators, and rounding/packing behavior.

Important symbols/configuration:
- Format/selector logic: `MX_fmt`, `VT_select`, `MX_FMT`, `MX_VT`, `QH_ELEM`, `OB_ELEM`
- Main entry points: `mdmx_cpr_op`, `mdmx_cc_op`, `mdmx_pick_op`, `mdmx_acc_op`, `mdmx_rac_op`, `mdmx_wacl`, `mdmx_wach`, `mdmx_round_op`, `mdmx_shuffle`
- Dispatch tables (`qh_func`, `ob_func`, `qh_acc`, `ob_acc`, `qh_round`, `ob_round`) map opcode families to element-wise helpers

Dependencies/integration:
- Uses `sim-main.h` register/FPR/ACC macros (`ValueFPR`, `SETFCC`, `GETFCC`, `ACC`)
- Intended to be called from generated instruction semantics, not to decode instructions itself

Risks:
- File explicitly relies on two’s-complement and sign-extending right shifts for signed types
- Many operations assume enum/op indexes are valid; bad decode inputs would index dispatch tables directly
- `Unpredictable()` paths halt behavior rather than model variant-specific hardware quirks

Study notes:
- The code is organized by semantic family: CPR writeback, CC tests, picks, accumulators, rounding, shuffle
- QH and OB paths are parallel; learning one usually explains the other
