# Research: sources/bpf-next/arch/microblaze/include/asm/flat.h

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/flat.h`
Purpose: relocation helpers for uClinux flat binaries on MicroBlaze, where some 32-bit addresses are split across `imm` + use instruction pairs. `flat_get_addr_from_rp()` and `flat_put_addr_at_rp()` decode/encode either split or direct references based on the high bit of `relval`. ABI relevance is high for flat-loader correctness.
