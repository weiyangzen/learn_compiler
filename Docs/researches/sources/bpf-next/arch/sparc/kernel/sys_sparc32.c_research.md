# Research: sources/bpf-next/arch/sparc/kernel/sys_sparc32.c

Source group: `group-000892-c894720ca38c`
Grouped report: `Docs/researches/groups/group-000892-c894720ca38c_research.md`

## `sources/bpf-next/arch/sparc/kernel/sys_sparc32.c`
- Purpose: 32-bit compat syscall adapters on sparc64, mainly for widened offsets, `stat64`, and signal-action translation.
- Important symbols: `COMPAT_SYSCALL_DEFINE*` wrappers, `cp_compat_stat64()`, `compat_sys_sparc_sigaction`, `compat_sys_rt_sigaction`.
- Dependencies: generic compat helpers (`compat_ptr`, `get_compat_sigset`, `put_compat_sigset`), VFS `kstat`, and native `ksys_*` helpers.
- Integration role: provides the compat entry points referenced by the generated syscall table for 32-bit tasks running on 64-bit kernels.
- Risks/study: ABI quirk is explicit in `sparc_sigaction`: negative `sig` values are expected and inverted before calling common handlers; `cp_compat_stat64()` hardcodes padding/field placement and is part of the userspace ABI.
