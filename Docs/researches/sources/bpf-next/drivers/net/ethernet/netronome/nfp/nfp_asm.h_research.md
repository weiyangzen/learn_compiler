# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_asm.h

Source group: `group-002605-00f3d1f809ed`
Grouped report: `Docs/researches/groups/group-002605-00f3d1f809ed_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_asm.h`
- Purpose: declarative header for Netronome instruction formats, operand encoding constants, abstract software-register representation, and assembler helper prototypes.
- Important symbols/config: extensive bitfield macros for branch/ALU/immediate/shift/load/command/multiply instructions; `swreg` encoding helpers (`reg_a`, `reg_b`, `reg_lm`, `reg_imm`, etc.); operand/result structs `nfp_insn_ur_regs` and `nfp_insn_re_regs`; ECC and CSR-related constants.
- Integration/risk notes: binary-tooling header consumed by `nfp_asm.c` and likely by offload code outside this subset. Study notes are the dual register-encoding schemes and how LMEM indexing/modifier bits are split across generic `swreg` fields.
