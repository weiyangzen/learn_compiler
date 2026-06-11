# Research: sources/bpf-next/arch/s390/include/asm/fpu.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/fpu.h`
Purpose/role: in-kernel FPU/vector state management API and policy layer. Key pieces are the `KERNEL_FPC`/`KERNEL_VXR_*` flag set, `kernel_fpu_begin()/end()`, user/kernel save-restore helpers, register conversion helpers, and `fpregs_store/load()`.

Dependencies/integration: built on `fpu-types.h`, `fpu-insn.h`, thread state fields, and atomic flag operations. Risks/study notes: the API is explicitly range-based to reduce save/restore costs and support nesting, but correctness depends on consistent flag/size pairing; the macros enforce that by checking requested vector count against the concrete `kernel_fpu_*` struct size.
