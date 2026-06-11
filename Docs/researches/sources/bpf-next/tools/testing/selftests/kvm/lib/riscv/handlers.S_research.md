# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/riscv/handlers.S

Source group: `group-004625-3dbd4a191f23`
Grouped report: `Docs/researches/groups/group-004625-3dbd4a191f23_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/riscv/handlers.S`
- Purpose: RISC-V guest exception entry that saves full register/CSR context, calls C exception routing, restores context, and returns with `sret`.
- Key symbols: `save_context`, `restore_context`, `exception_vectors`.
- Dependencies/integration: calls `route_exception` from `riscv/processor.c`; saved layout must match the `pt_regs`/register structure expected by that C code.
- Risks/study notes: register save order and stack layout are ABI-critical. The handler preserves `sepc`, `sstatus`, `stval`, and `scause` explicitly.
