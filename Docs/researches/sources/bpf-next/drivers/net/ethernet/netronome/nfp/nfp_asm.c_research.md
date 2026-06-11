# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_asm.c

Source group: `group-002605-00f3d1f809ed`
Grouped report: `Docs/researches/groups/group-002605-00f3d1f809ed_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_asm.c`
- Purpose: microcode-assembly support routines for Netronome instruction encoding/patching: branch offsets, immediate extraction/modification, software-register encoding, and ustore ECC generation.
- Important symbols/config: `cmd_tgt_act[]` maps abstract command targets to token/opcode fields; `br_*` and `immed_*` manipulate encoded instructions; `swreg_to_unrestricted()` / `swreg_to_restricted()` translate the abstract `swreg` format to hardware operand encodings; `nfp_ustore_calc_ecc_insn()` computes ECC bits using fixed polynomials.
- Integration/risk notes: pairs with `nfp_asm.h` and is ABI/tooling-relevant for any BPF/offload compiler path. Risks are strict encoding assumptions, logged-but-nonfatal invalid operand cases returning zeroed encodings, and the distinction between restricted/unrestricted immediates and LMEM modes.
