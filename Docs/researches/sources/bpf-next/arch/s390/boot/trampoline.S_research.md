# Research: sources/bpf-next/arch/s390/boot/trampoline.S

Source group: `group-000863-f43c2e81d8e3`
Grouped report: `Docs/researches/groups/group-000863-f43c2e81d8e3_research.md`

## `sources/bpf-next/arch/s390/boot/trampoline.S`
- Purpose: tiny assembly jump trampoline to load the final kernel PSW.
- Important symbols: `jump_to_kernel` executes `lpswe 0(%r2)`.
- Dependencies/integration: called at end of `startup_kernel()` with prepared PSW; intentionally separate from `__load_psw()` so GDB lx-symbol tooling can breakpoint it distinctly.
- Risks/study notes: ABI is minimal and architecture-specific: `%r2` must point to a valid PSW image.
