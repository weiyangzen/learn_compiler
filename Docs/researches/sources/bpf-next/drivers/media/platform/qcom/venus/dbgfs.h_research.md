# Research: sources/bpf-next/drivers/media/platform/qcom/venus/dbgfs.h

Source group: `group-002199-6bdee3383b0b`
Grouped report: `Docs/researches/groups/group-002199-6bdee3383b0b_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/dbgfs.h`
- Purpose: debugfs declarations and the inline SSR fault-injection predicate.
- Important symbols: `venus_fault_inject_ssr()` returns `should_fail(&venus_ssr_attr, 1)` under `CONFIG_FAULT_INJECTION`, otherwise always false.
- Dependencies/integration: used by the IRQ thread path to trigger synthetic subsystem-restart events during testing.
- Risks/study notes: tiny header, but it is the only visible hook that turns generic fault-injection infrastructure into Venus-specific SSR testing behavior.
