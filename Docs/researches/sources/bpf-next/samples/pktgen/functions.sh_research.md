# Research: sources/bpf-next/samples/pktgen/functions.sh

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/pktgen/functions.sh`
- Purpose: shared shell helpers for pktgen sample scripts.
- Key symbols: logging helpers (`err`, `warn`, `info`), pktgen control wrappers (`pg_ctrl`, `pg_thread`, `pg_set`, `proc_cmd`), privilege helper `root_check_run_with_sudo`, NUMA/IRQ discovery helpers, and IP/port parsing/validation helpers for IPv4/IPv6.
- Dependencies/integration: all higher-level pktgen scripts source this file; assumes `/proc/net/pktgen` ABI and Bash 3+ features.
- Risks/study notes: `set -o errexit` means helper failures terminate scripts aggressively; `proc_cmd()` parses pktgen result text and reports non-`OK` outcomes, which is central to understanding the surrounding scripts’ control flow.
