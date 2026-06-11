# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/irq.py

Source group: `group-004610-d1991a32906b`
Grouped report: `Docs/researches/groups/group-004610-d1991a32906b_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/irq.py`
Purpose: verify that drivers expose IRQs per NAPI instance and preserve IRQ affinity across disruptive reconfiguration. Important symbols are `_check_reconfig()`, which rewrites `/proc/irq/*/smp_affinity`, then runs queue resize, XDP attach/detach, or ifdown/ifup callbacks; `check_irqs_reported()` checks netdev netlink `napi_get()` metadata consistency. Dependencies are `NetDrvEnv`, `EthtoolFamily`, `NetdevFamily`, `ip`, `cmd`, and direct `/proc/irq` access; integration role is guarding driver control-plane behavior around IRQ/NAPI lifecycle. Risks/study notes: affinity writes are host-global and require cleanup, devices without per-NAPI IRQ info are skipped, and queue reconfigure logic distinguishes combined vs rx-only channel models.
