# Research: sources/bpf-next/tools/testing/selftests/kvm/include/riscv/arch_timer.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/riscv/arch_timer.h`
- Purpose: RISC-V SSTC timer helpers exposing `timer_freq`, cycle/time conversions, CSR time/stimecmp access, IRQ masking, comparator programming, and busy-wait delay.
- Dependencies/integration: uses `asm/csr.h` and VDSO `cpu_relax`; intended for guest timer tests. Risk/study: `static unsigned long timer_freq;` in a header creates one TU-local copy per translation unit, so initialization must happen per TU or consumers see inconsistent zero/default state.
