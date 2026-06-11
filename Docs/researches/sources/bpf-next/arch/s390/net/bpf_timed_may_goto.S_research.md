# Research: sources/bpf-next/arch/s390/net/bpf_timed_may_goto.S

Source group: `group-000874-26baff038071`
Grouped report: `Docs/researches/groups/group-000874-26baff038071_research.md`

## `sources/bpf-next/arch/s390/net/bpf_timed_may_goto.S`
- Purpose: assembly helper implementing `arch_bpf_timed_may_goto` with a special calling convention used by the s390 BPF JIT.
- Important symbols: frame layout constants checked against `__SF_BACKCHAIN`; thunk generation via `GEN_BR_THUNK %r1`; exported `SYM_FUNC_START(arch_bpf_timed_may_goto)`.
- Dependencies/config: relies on stack frame ABI constants, branch thunk machinery, and C helper `bpf_check_timed_may_goto`.
- Integration role: JIT-emitted helper target for timed may-goto logic; preserves almost all GPRs and returns through `%r0` instead of standard ABI.
- Risks: tightly coupled to comments in `bpf_jit_comp.c`; any ABI drift between the JIT and this assembly breaks execution silently.
- Study notes: arguments come in `%r12/%r13`, return value in `%r12`, and `%r0` carries the return address.
