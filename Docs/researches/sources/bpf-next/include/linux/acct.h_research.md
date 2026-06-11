# Research: sources/bpf-next/include/linux/acct.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/linux/acct.h`
- Purpose: kernel-side BSD process accounting definitions plus time conversion helpers.
- Important symbols/configuration: accounting hooks `acct_collect()`, `acct_process()`, `acct_exit_ns()` are real only under `CONFIG_BSD_PROCESS_ACCT`; `ACCT_VERSION`, `AHZ`, and `acct_t` depend on `CONFIG_BSD_PROCESS_ACCT_V3` and `CONFIG_M68K`; inline `jiffies_to_AHZ()` and `nsec_to_AHZ()` convert kernel time bases into accounting units with compile-time optimized cases.
- Dependencies/integration: includes UAPI `linux/acct.h`, `linux/jiffies.h`, and optional `pid_namespace`.
- Risks: accounting record format changes with config/arch; time conversion paths use integer arithmetic with documented approximation/overflow tradeoffs in the generic `nsec_to_AHZ()` branch.
- Study notes: the comments document historical on-disk format versions, which matters for tooling compatibility.
