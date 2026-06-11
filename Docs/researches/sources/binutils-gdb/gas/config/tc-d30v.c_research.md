# Research: sources/binutils-gdb/gas/config/tc-d30v.c

Source group: `group-000180-4fc1be20d1b3`
Grouped report: `Docs/researches/groups/group-000180-4fc1be20d1b3_research.md`

## `sources/binutils-gdb/gas/config/tc-d30v.c`
- Purpose: GAS backend for Mitsubishi D30V, handling 64-bit VLIW bundles, short/long format selection, packing, hazard insertion, and alignment.
- Important symbols/config: `warn_nops`, `Optimizing`, `warn_register_name_conflicts`, `exec_type_enum`, rotating `FixUps`, multiply hazard flags (`cur_mul32_p`, `prev_mul32_p`), explicit-parallel flags, `cur_left_kills_right_p`, and section alignment trackers `d30v_current_align*`.
- Dependencies/integration: uses `opcode/d30v.h` opcode/format/operand tables, GAS frag/fixup machinery, `dwarf2_emit_insn`, ELF section helpers, and D30V relocation codes. Target hooks include `md_assemble`, `md_apply_fix`, `d30v_cleanup`, label/line/alignment helpers, and custom pseudo-ops for `.align`, `.text`, `.data`, `.section`.
- Core behavior: `find_format` chooses among multiple encodings using operand types, range checks, `.s/.l` suffixes, and PC-relative symbol fit tests. `parallel_ok` and `write_2_short` enforce D30V execution-unit and hazard rules. `d30v_align` auto-aligns code/labels and retargets labels moved by alignment. `md_assemble` also inserts NOPs around word-multiply hazards and special “left kills right” cases.
- Risks/study notes: much more stateful than D10V; VLIW hazard rules are encoded procedurally and are hard to validate locally; alignment mutates label frag/value pairs by scanning the symbol list; relocation handling depends on bundle half selection and `_R` variants; symbol/register ambiguity is partly resolved by reparsing.
