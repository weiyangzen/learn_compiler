# Research: sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace-tm.c

Source group: `group-000823-18e1fed1feaa`
Grouped report: `Docs/researches/groups/group-000823-18e1fed1feaa_research.md`

## `sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace-tm.c`
Purpose: regset support for transactional memory checkpointed state and TM-specific SPRs.

Important symbols/configuration: `flush_tmregs_to_thread()` snapshots live TM state for current tasks; `tm_*_active/get/set` families expose checkpointed GPR/FPR/VMX/VSX state, TM SPRs (`TFHAR`, `TEXASR`, `TFIAR`), and checkpointed `TAR/PPR/DSCR`; functions generally return `-ENODEV` if the CPU lacks TM and `-ENODATA` if the task is not currently transactional.

Dependencies/integration: tied to `CONFIG_PPC_TRANSACTIONAL_MEM`, `cpu_has_feature(CPU_FTR_TM)`, TM reclaim/save helpers, and regset table entries in `ptrace-view.c`.

Risks: correctness depends on flushing all relevant live state in the right order; active-vs-inactive transaction checks are pervasive; some setters selectively preserve MSR/debug semantics rather than bluntly copying raw register images.

Study notes: the key mental model is “current live state” vs “checkpointed abort state”; the file handles only the latter ABI.
