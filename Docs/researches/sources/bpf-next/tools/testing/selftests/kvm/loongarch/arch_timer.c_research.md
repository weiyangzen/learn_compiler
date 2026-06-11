# Research: sources/bpf-next/tools/testing/selftests/kvm/loongarch/arch_timer.c

Source group: `group-004626-f8a382f24716`
Grouped report: `Docs/researches/groups/group-004626-f8a382f24716_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/loongarch/arch_timer.c`
- Purpose: LoongArch guest timer test covering periodic, one-shot, emulated-idle, and monotonic counter behavior using CSR timer registers and guest IRQ handling.
- Important symbols/config: `do_idle()`, `guest_irq_handler()`, `guest_test_period_timer()`, `guest_test_oneshot_timer()`, `guest_test_emulate_timer()`, `guest_time_count_test()`, `guest_code()`, `test_vm_create()`. Uses `CSR_TCFG_PERIOD`, `INT_TI`, `CSR_TINTCLR_TI`, and shared `test_args` / `vcpu_shared_data`.
- Dependencies/integration/risk/study notes: integrates timer helpers, LoongArch CSR accessors, exception-table setup, and ucall completion. Risk is timing sensitivity: correctness depends on configurable error margins and assumes timer/IRQ virtualization latencies stay within bounds. Study the IRQ handler first because the periodic vs one-shot split is encoded there.
