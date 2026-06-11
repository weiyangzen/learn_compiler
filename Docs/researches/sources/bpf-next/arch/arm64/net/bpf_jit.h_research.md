# Research: sources/bpf-next/arch/arm64/net/bpf_jit.h

Source group: `group-000743-32f37d6acb95`
Grouped report: `Docs/researches/groups/group-000743-32f37d6acb95_research.md`

## `sources/bpf-next/arch/arm64/net/bpf_jit.h`
- Purpose: instruction-construction macro layer for the arm64 BPF JIT, wrapping `aarch64_insn_gen_*` helpers into compact JIT-friendly encoders.
- Important symbols/config: register aliases (`A64_R`, `A64_FP`, `A64_SP`), branch/load-store/atomic/arithmetic/logical/bitfield/system-register macros, plus BTI/PAC/barrier helpers like `A64_BTI_C`, `A64_PACIASP`, `A64_DMB_ISH`, `A64_MRS_TPIDR_EL1`. Almost every macro funnels through `asm/insn.h` generators.
- Dependencies/integration: this header is the code-emission vocabulary for `bpf_jit_comp.o` and related arm64 JIT code, abstracting raw encodings while preserving control over exact instruction forms and variants.
- Risks/study notes: many macros embed AArch64 encoding constraints directly, such as shifted branch immediates and 32/64-bit `sf` variants, so misuse can silently produce invalid or out-of-range instructions. It is worth studying which macros imply acquire/release ordering, contiguous literal offset semantics, and page-protection-sensitive instructions like BTI/PAC.
