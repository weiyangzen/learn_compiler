# Research: sources/bpf-next/include/linux/rcu_notifier.h

Source group: `group-003805-3c762ffb6997`
Grouped report: `Docs/researches/groups/group-003805-3c762ffb6997_research.md`

## `sources/bpf-next/include/linux/rcu_notifier.h`
Optional notifier-chain API for RCU CPU stall reporting. The actionable symbols are the stall action constants plus register/unregister APIs that degrade to `-EEXIST`/`-ENOENT` stubs when the feature is unavailable; callers must treat it as a conditional capability.
