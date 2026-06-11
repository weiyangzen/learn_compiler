# Research: sources/bpf-next/arch/parisc/kernel/signal32.c

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/signal32.c`
- Purpose/integration: Compat signal context save/restore for 32-bit user processes on a 64-bit kernel, including preservation of truncated upper halves via a hidden register file.
- Key symbols/deps/risks/study notes: `restore_sigcontext32()` and `setup_sigcontext32()` marshal `compat_sigcontext` plus `compat_regfile` into full 64-bit `pt_regs`. This file is ABI-fragile by design: user-visible 32-bit state is paired with a private trailing structure for upper halves, so layout changes or mismatched producer/consumer assumptions would silently corrupt compat signal handling.
