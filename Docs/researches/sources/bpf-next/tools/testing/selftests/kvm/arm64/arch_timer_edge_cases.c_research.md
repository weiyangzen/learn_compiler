# Research: sources/bpf-next/tools/testing/selftests/kvm/arm64/arch_timer_edge_cases.c

Source group: `group-004622-b4d37d1c2e74`
Grouped report: `Docs/researches/groups/group-004622-b4d37d1c2e74_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/arch_timer_edge_cases.c`
- Purpose: exhaustive arm64 timer edge-case suite covering past/future timers, oversized TVAL behavior, counter moves, reprogramming, repeated firing, masking, migration-assisted waits, and userspace-driven counter manipulation.
- Important symbols/config: `CVAL_MAX`, `TVAL_MAX/MIN`, `shared_data`, `enum sync_cmd`, `sleep_method[]`, `irq_wait_method[]`, `guest_irq_handler()`, many `test_*` helpers, `handle_sync()`.
- Dependencies/integration: uses GIC/VGIC, timer helpers, guest sync ucalls, and host-side vCPU register injection (`KVM_REG_ARM_{P}TIMER_CNT`).
- Integration role: guest asks userspace to sleep, yield, migrate, or set counters via `GUEST_SYNC_ARGS`; host loop interprets commands and resumes execution.
- Risks: many waits have no intrinsic timeout and rely on outer runner timeouts; behavior is highly timing- and architecture-sensitive.
- Study notes: the test matrix is organized by reusable templates (`test_set_cnt_after_xval`, `test_xval_check_no_irq`, `test_reprogramming_timer`), which is the easiest way to understand coverage.
