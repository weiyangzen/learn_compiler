# Research: sources/bpf-next/tools/power/cpupower/cpupower.sh

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/cpupower/cpupower.sh`
Purpose: shell helper executed by the systemd unit to apply configured cpupower settings.

Important symbols/configuration: if `FREQ` is set it calls `cpupower frequency-set -f`; otherwise applies governor/min/max; then optionally applies `PERF_BIAS` and `EPP`; `ESTATUS` accumulates failure.

Dependencies: installed `cpupower` binary and environment variables from `cpupower-service.conf`.

Integration role: bridges static service config into concrete cpupower CLI invocations.

Risks/study notes: assumes CLI syntax and subcommands remain stable; output is discarded, so debugging failures requires checking journal/exit code.
