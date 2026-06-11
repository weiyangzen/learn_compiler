# Research: sources/bpf-next/include/uapi/asm-generic/signal.h

Source group: `group-003861-d2fcad428693`
Grouped report: `Docs/researches/groups/group-003861-d2fcad428693_research.md`

## `sources/bpf-next/include/uapi/asm-generic/signal.h`
Purpose: generic UAPI signal numbers, `sigset_t`, `struct sigaction`, and alt-stack type definitions.

- Important symbols/config: `_NSIG=64`, `_NSIG_WORDS`; standard `SIG*` numeric assignments including `SIGRTMIN=32`; fallback stack sizes `MINSIGSTKSZ`, `SIGSTKSZ`; `sigset_t`; `old_sigset_t`; `struct sigaction`; `stack_t`.
- Dependencies: `linux/types.h`; `asm-generic/signal-defs.h`; optional `SA_RESTORER`.
- Integration role: main architecture-neutral signal-number contract for libc, syscall wrappers, and code using `sigaction`, `sigaltstack`, or signal masks.
- Risks: signal numbers are ABI constants; `SIGRTMAX` remains overrideable. `sa_mask` is intentionally last for extensibility. `SA_RESTORER` alters struct layout.
- Study notes: this file is the bridge between low-level flag defs and high-level signal/user-context structs.
