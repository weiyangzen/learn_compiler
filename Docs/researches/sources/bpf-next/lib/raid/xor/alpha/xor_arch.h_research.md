# Research: sources/bpf-next/lib/raid/xor/alpha/xor_arch.h

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/alpha/xor_arch.h`
- Alpha arch hook for XOR init: exports the two Alpha templates and picks policy at boot.
- `arch_xor_init()` forces `xor_block_alpha_prefetch` on EV6 via `implver() == IMPLVER_EV6`; otherwise it registers generic `8regs`/`32regs` plus both Alpha variants for benchmarking. Study note: this file is policy only, with CPU feature detection delegated to `<asm/special_insns.h>`.
