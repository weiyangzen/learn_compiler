# Research: sources/bpf-next/arch/arm/probes/decode-arm.h

Source group: `group-000717-3980041ce5a4`
Grouped report: `Docs/researches/groups/group-000717-3980041ce5a4_research.md`

## `sources/bpf-next/arch/arm/probes/decode-arm.h`
Purpose: ARM decoder interface and action enumeration shared with probe backends.

Important symbols/configuration: `enum probes_arm_action` names all ARM decode outcomes (`PROBES_BRANCH_IMM`, `PROBES_LOAD`, `PROBES_BITFIELD`, `PROBES_LDMSTM`, etc.); prototypes for the simulation helpers; declaration of `probes_decode_arm_table` and `arm_probes_decode_insn()`.

Dependencies: `decode.h` for core probe-decode types.

Integration role: defines the action namespace consumed by decode tables here and by execution/emulation logic elsewhere in the probes subsystem.

Risks: action enums are ABI-like within the probe subsystem; table entries and action handler arrays must stay in sync.

Study notes: this header is best read alongside `decode-arm.c`; the enum gives a compact inventory of which ARM instruction families are supported.
