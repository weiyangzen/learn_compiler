# Research: sources/bpf-next/tools/testing/selftests/kvm/riscv/arch_timer.c

Source group: `group-004626-f8a382f24716`
Grouped report: `Docs/researches/groups/group-004626-f8a382f24716_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/riscv/arch_timer.c`
- Purpose: RISC-V SSTC timer interrupt test validating guest `vstimecmp`-driven timer IRQ delivery and timing accuracy across multiple vCPUs.
- Important symbols/config: `timer_irq` defaulting to `IRQ_S_TIMER`, `guest_irq_handler()`, `guest_run()`, `guest_code()`, `test_vm_create()` requiring `KVM_RISCV_ISA_EXT_SSTC`, vector-table initialization, and guest timer frequency sync via `RISCV_TIMER_REG(frequency)`.
- Dependencies/integration/risk/study notes: integrates RISC-V vector-table helpers, timer helpers, shared test args/data, and ucalls. Risk is timing sensitivity similar to other timer tests, plus hard dependency on SSTC availability. Study `test_vm_create()` because it shows the required RISC-V guest IRQ setup sequence.
