# Research: sources/bpf-next/arch/powerpc/include/asm/static_call.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/static_call.h`
- PowerPC-specific static-call trampoline generator macros.
- `__PPC_SCT` emits an aligned text trampoline with an initial branch instruction, a CTR-based indirect tail, a `ret0` path, and embedded patchable data; helpers expose offsets `PPC_SCT_RET0`, `PPC_SCT_DATA`, and define `ARCH_DEFINE_STATIC_CALL_*_TRAMP`.
- Integration role is the arch backend for Linux static calls/jump-label-like patching.
- Risks/study notes: this is instruction-layout sensitive by construction; the hard-coded offsets must stay consistent with emitted asm, and `CALL_INSN_SIZE` is fixed at 4 despite trampolines containing more code.
