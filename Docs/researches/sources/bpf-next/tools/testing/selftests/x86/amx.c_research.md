# Research: sources/bpf-next/tools/testing/selftests/x86/amx.c

Source group: `group-004675-c6e90f8a8779`
Grouped report: `Docs/researches/groups/group-004675-c6e90f8a8779_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/amx.c`
- Purpose: validates AMX XTILEDATA permission gating, signal-frame sizing/masks, sigaltstack sizing rules, fork inheritance rules, and generic xstate save/restore behavior.
- Important symbols/config: `XFEATURE_MASK_XTILE*`; global `xtiledata`; `stashed_xsave`; SIGILL handler `handle_noperm()` inspects `ucontext` XSAVE buffer; arch_prctl constants `ARCH_GET_XCOMP_*`/`ARCH_REQ_XCOMP_PERM`.
- Dependencies: 64-bit x86, kernel AMX support, `xstate.h` helpers (`alloc_xbuf`, `xsave`, `xrstor`, metadata parsing), `helpers.h`, `arch_prctl`, signal/ucontext machinery.
- Integration role: combines AMX-specific policy tests with shared `test_xstate(XFEATURE_XTILEDATA)` to verify context switching, ptrace, and signal handling once permission is granted.
- Risks: assumes faulting `XRSTOR` instruction length is 3 bytes when advancing `REG_RIP`; signal handler appends to a global buffer and accumulates global error counts; many checks depend on kernel XSAVE layout details.
- Study notes: two orthogonal themes exist here: permission acquisition (`ARCH_REQ_XCOMP_PERM` + altstack size) and state inheritance/non-inheritance (`fork()` plus generic xstate tests).
