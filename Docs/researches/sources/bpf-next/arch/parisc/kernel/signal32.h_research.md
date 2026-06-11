# Research: sources/bpf-next/arch/parisc/kernel/signal32.h

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/signal32.h`
- Purpose/integration: Defines the compat `ucontext`, hidden `compat_regfile`, `compat_rt_sigframe`, and sizing constants used by `signal.c` and `signal32.c`.
- Key symbols/deps/risks/study notes: `struct compat_ucontext`, `struct compat_regfile`, `struct compat_rt_sigframe`, `PARISC_RT_SIGFRAME_SIZE32`, and the `restore/setup_sigcontext32()` declarations are the visible compat-frame contract. The hidden-register-file comment is the key study note: this is intentionally non-portable, not guaranteed-stable storage glued after the normal 32-bit frame.
