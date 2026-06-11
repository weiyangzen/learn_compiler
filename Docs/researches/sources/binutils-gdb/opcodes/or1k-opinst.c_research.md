# Research: sources/binutils-gdb/opcodes/or1k-opinst.c

Source group: `group-000573-83acca48a07f`
Grouped report: `Docs/researches/groups/group-000573-83acca48a07f_research.md`

## `sources/binutils-gdb/opcodes/or1k-opinst.c`
Purpose: machine-generated semantic operand-instance table for OR1K. It describes, per instruction format, which architectural resources are read/written and with what CGEN hardware/mode metadata.

Important symbols/configuration: each `sfmt_*_ops` array is a sequence of `CGEN_OPINST` entries marked `INPUT`, `OUTPUT`, `COND_REF`, `END`. Examples include branch dependence on `pc` and `sys_sr_f`, overflow/carry flag traffic for arithmetic, atomic reservation/address handling for `l.lwa`/`l.swa`, and FP mode/register usage for `lf.*`.

Dependencies: `or1k-desc.h` for hardware IDs (`HW_H_*`) and operand IDs, `or1k-opc.h` for `MAX_INSNS`.

Integration role: `or1k_cgen_init_opinst_table` assigns `insns[i].opinst`, enabling simulators/analysis layers to reason about dataflow and side effects beyond plain opcode matching.

Risks: the table is index-coupled to `CGEN_INSN_TYPE`; any mismatch with `or1k-opc.h`/`or1k-opc.c` would silently attach wrong semantics. Many semantic names are stringly encoded CGEN-generated helpers, so debugging requires generator context.

Study notes: this file is where architectural meaning becomes visible: flag-setting behavior, MAC accumulator usage, conditional writes, and FP rounding-mode dependencies are explicit here even when opcode encodings are not.
