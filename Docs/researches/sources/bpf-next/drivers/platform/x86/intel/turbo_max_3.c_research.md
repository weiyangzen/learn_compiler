# Research: sources/bpf-next/drivers/platform/x86/intel/turbo_max_3.c

Source group: `group-003087-96f5bdb6b06e`
Grouped report: `Docs/researches/groups/group-003087-96f5bdb6b06e_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/turbo_max_3.c`
Legacy non-HWP Intel Turbo Boost Max 3.0 enumerator that queries favored-core priority through `MSR_OC_MAILBOX` on CPU online and enables scheduler ITMT support when asymmetric priorities are observed. It depends on CPU model matching, CPU hotplug, and scheduler ITMT hooks; integration role is discovery-only, not runtime control. Risks/study notes: mailbox polling uses only two retries, so slow firmware may suppress ITMT enablement, and the file is built as init-time logic with no explicit teardown path.
