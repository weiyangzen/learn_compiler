# Research: sources/bpf-next/kernel/rcu/Kconfig.debug

Source group: `group-003926-35e77ca86871`
Grouped report: `Docs/researches/groups/group-003926-35e77ca86871_research.md`

## `sources/bpf-next/kernel/rcu/Kconfig.debug`
Purpose: debug/test configuration surface for RCU correctness, tracing, torture modules, stall reporting, and strict-grace-period experiments.

Important symbols/configuration: `PROVE_RCU`, `PROVE_RCU_LIST`, `RCU_SCALE_TEST`, `RCU_TORTURE_TEST`, `RCU_REF_SCALE_TEST`, stall controls (`RCU_CPU_STALL_TIMEOUT`, `RCU_EXP_CPU_STALL_TIMEOUT`, `RCU_CPU_STALL_CPUTIME`, `RCU_CPU_STALL_NOTIFIER`), tracing (`RCU_TRACE`), and experimental/test-only flags like `RCU_STRICT_GRACE_PERIOD`, `RCU_DYNTICKS_TORTURE`, and `TRIVIAL_PREEMPT_RCU`.

Dependencies: mainly `DEBUG_KERNEL`, `RCU_EXPERT`, `RCU_STALL_COMMON`, and selected torture infrastructure.

Integration role: gates compilation of the RCU scale/torture modules and additional debugging instrumentation referenced from `rcu.h` and test modules like `rcuscale.c`.

Risks: many options intentionally degrade performance or alter timing behavior to flush out bugs. `RCU_CPU_STALL_NOTIFIER` is explicitly described as dangerous because notifier bugs can suppress stall diagnostics.

Study notes: unlike the main Kconfig, this file is mostly about observability and stress tools. It explains why some code in `rcu.h` is stubbed or active only under debug/test configs.
