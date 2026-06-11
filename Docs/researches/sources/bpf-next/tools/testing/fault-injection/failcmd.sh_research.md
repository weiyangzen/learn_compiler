# Research: sources/bpf-next/tools/testing/fault-injection/failcmd.sh

Source group: `group-004569-eebda0898614`
Grouped report: `Docs/researches/groups/group-004569-eebda0898614_research.md`

## `sources/bpf-next/tools/testing/fault-injection/failcmd.sh`
- Purpose: run a command with kernel fault-injection knobs configured for slab or page-allocation failures.
- Important symbols/configuration: `FAILCMD_TYPE` env selects `failslab` vs `fail_page_alloc`; option forwarding into debugfs fault attributes; `restore_values()` trap; `exit_if_not_hex()` for address-range knobs.
- Dependencies: root, mounted debugfs, corresponding fault-injection debugfs directory, `/proc/sys/vm/oom_kill_allocating_task`.
- Integration role: operational test utility for reproducible allocation-failure scenarios around arbitrary commands.
- Risks: writes global kernel fault-injection state, so misuse affects the whole system; only some parameters are validated; command is executed via `bash -c`.
- Study notes: `echo 1 > /proc/self/make-it-fail` scopes injection to the target task when task filtering is enabled.
