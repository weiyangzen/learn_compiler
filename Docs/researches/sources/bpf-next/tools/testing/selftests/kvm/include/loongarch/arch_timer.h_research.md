# Research: sources/bpf-next/tools/testing/selftests/kvm/include/loongarch/arch_timer.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/loongarch/arch_timer.h`
- Purpose: LoongArch timer helper layer built around a constant 100MHz timer, with cycle/time conversion macros, CSR reads/writes, IRQ enable/disable, comparator programming, and busy-wait delay helpers.
- Dependencies/integration: depends on `processor.h` for `csr_read/csr_write` and `cpu_relax`; guest timer tests can use these directly without open-coding CSR access. Risk/study: timing math assumes the fixed `TIMER_FREQ`; if the execution environment differs, delays and timer assertions skew.
