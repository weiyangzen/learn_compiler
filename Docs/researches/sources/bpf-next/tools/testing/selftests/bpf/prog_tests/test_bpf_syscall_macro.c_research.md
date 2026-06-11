# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_bpf_syscall_macro.c

Source group: `group-004587-11f473f662c2`
Grouped report: `Docs/researches/groups/group-004587-11f473f662c2_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_bpf_syscall_macro.c`
- Purpose: verifies syscall argument extraction helpers/macros, including CO-RE variants and `BPF_KPROBE_SYSCALL`, against `prctl()` and `splice()` invocations.
- Important symbols: expected args `exp_arg1..5`; BSS fields `arg*`, `arg*_core`, `option_syscall`, and `splice_*`; explicit x86_64 exception that `PT_REGS_PARM4(_CORE)` cannot recover arg4 from `cx`.
- Dependencies: `bpf_syscall_macro.skel.h`, kprobe attachment, libc syscalls `prctl()` and `splice()`.
- Integration role: regression test for macro-generated syscall wrappers and architecture-specific argument extraction behavior.
- Risks: partially arch-specific by design; assertions differ on `__x86_64__`. Requires working kprobe attachment and syscall symbol mapping.
- Study notes: the useful takeaway is the contrast between direct syscall arg helpers, CO-RE syscall arg helpers, and the special `BPF_KPROBE_SYSCALL` wrapper.
