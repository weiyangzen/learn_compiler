# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/arm64/gic.c

Source group: `group-004625-3dbd4a191f23`
Grouped report: `Docs/researches/groups/group-004625-3dbd4a191f23_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/arm64/gic.c`
- Purpose: thin guest-side ARM GIC abstraction layer that exposes generic interrupt-controller operations while selecting an implementation once per VM.
- Key symbols: global `gic_common_ops`, `gic_lock`, `gic_dist_init()`, and exported wrappers like `gic_irq_enable()`, `gic_get_and_ack_irq()`, `gic_set_eoi()`, `gic_irq_set_pending()`.
- Dependencies/integration: depends on `gic_private.h` for the ops table, `spinlock.h` for one-time init protection, and `processor.h` for `guest_get_vcpuid()`. Currently only `GIC_V3` is wired up via `gicv3_ops`.
- Risks/study notes: all APIs assert `gic_common_ops` was initialized. The memory barrier `dsb(sy)` after distributor init is important because all vCPUs share the singleton state.
