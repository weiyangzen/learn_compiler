# Research: sources/bpf-next/kernel/bpf/Kconfig

Source group: `group-003898-fd943bc7291b`
Grouped report: `Docs/researches/groups/group-003898-fd943bc7291b_research.md`

## `sources/bpf-next/kernel/bpf/Kconfig`
- Purpose: Kconfig surface for enabling the BPF subsystem, syscall API, JIT modes, preload config, and BPF LSM instrumentation.
- Important configuration: `BPF`, `BPF_SYSCALL`, `BPF_JIT`, `BPF_JIT_ALWAYS_ON`, `BPF_JIT_DEFAULT_ON`, `BPF_UNPRIV_DEFAULT_OFF`, `BPF_LSM`, plus arch capability toggles `HAVE_CBPF_JIT`, `HAVE_EBPF_JIT`, `ARCH_WANT_DEFAULT_BPF_JIT`.
- Dependencies: `BPF_SYSCALL` selects several kernel services (`IRQ_WORK`, RCU flavors, `BINARY_PRINTF`, net helpers); `BPF_LSM` depends on `BPF_EVENTS`, `SECURITY`, and `BPF_JIT`.
- Integration role: controls which BPF sources in `kernel/bpf/` are built and how runtime policy defaults are initialized.
- Risks: `BPF_JIT_ALWAYS_ON` removes interpreter fallback; unprivileged-BPF default-off changes security posture; config combinations directly gate map types, kfuncs, and LSM support.
- Study notes: read this alongside the Makefile to understand feature-to-object mapping.
