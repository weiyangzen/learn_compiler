# Research: sources/bpf-next/arch/loongarch/kvm/timer.c

Source group: `group-000750-6755fb810f45`
Grouped report: `Docs/researches/groups/group-000750-6755fb810f45_research.md`

## `sources/bpf-next/arch/loongarch/kvm/timer.c`
- Emulates/saves/restores the guest timer, switching between hardware timer use while running and an `hrtimer` while blocked in host context.
- `kvm_init_timer()` sets the guest timer frequency scale and zeroes guest `TVAL`; `kvm_swtimer_wakeup()` queues `INT_TI` and wakes a blocked vCPU.
- `kvm_save_timer()` snapshots `TCFG`, `TVAL`, and `ESTAT`; `_kvm_save_timer()` converts remaining guest ticks into an absolute `ktime_t expire` and arms a pinned hard hrtimer when the vCPU blocks.
- `kvm_restore_timer()` writes guest timer CSRs back, handles one-shot-expired vs periodic-expired cases carefully, and may inject/clear timer IRQ state to avoid spurious interrupts.
- Risks/study notes: timer semantics are architecture-specific and subtle around expired one-shot timers (`TVAL > TCFG`), blocked-vCPU cancellation, and the interaction between software timer wakeups and direct hardware CSR restoration.
