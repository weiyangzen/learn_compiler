# Research: sources/bpf-next/include/uapi/asm-generic/siginfo.h

Source group: `group-003861-d2fcad428693`
Grouped report: `Docs/researches/groups/group-003861-d2fcad428693_research.md`

## `sources/bpf-next/include/uapi/asm-generic/siginfo.h`
Purpose: generic UAPI definition of `siginfo_t`, `sigevent_t`, and signal-code namespaces used by signal delivery syscalls and libc wrappers.

- Important symbols/config: `sigval_t`; `SI_MAX_SIZE`; arch override hooks `__ARCH_SI_BAND_T`, `__ARCH_SI_CLOCK_T`, `__ARCH_SI_ATTRIBUTES`, `__ARCH_HAS_SWAPPED_SIGINFO`; `union __sifields`; accessor macros like `si_pid`, `si_addr`, `si_pkey`; `SI_*`, `ILL_*`, `FPE_*`, `SEGV_*`, `BUS_*`, `TRAP_*`, `CLD_*`, `POLL_*`, `SYS_*`, `SIGEV_*`.
- Dependencies: `linux/compiler.h` for `__user`/alignment helpers, `linux/types.h` for kernel-sized scalar types.
- Integration role: foundational ABI for `rt_sigaction`, `rt_sigqueueinfo`, `waitid`, POSIX timers, seccomp/SYS signals, perf trap reporting, and userspace signal handlers.
- Risks: explicitly ABI-fragile; comments warn that adding 64-bit or higher-alignment fields can break 32-bit layout. `si_code` sign semantics are overloaded (`SI_FROMUSER`, `SI_FROMKERNEL`). Nested fault payloads depend on careful padding via `__ADDR_BND_PKEY_PAD`.
- Study notes: track how `siginfo_t` is “fixed-size union + accessor macros”; understand swapped field order for some arches and how `sigevent_t` pads to `SIGEV_MAX_SIZE`.
