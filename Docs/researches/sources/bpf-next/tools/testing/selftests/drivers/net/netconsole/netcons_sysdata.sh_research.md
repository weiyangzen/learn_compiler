# Research: sources/bpf-next/tools/testing/selftests/drivers/net/netconsole/netcons_sysdata.sh

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/netconsole/netcons_sysdata.sh`
- Purpose: validates netconsole “sysdata” runtime metadata fields (`cpu`, `taskname`, `release`, `msgid`) and their enable/disable toggles.
- Important symbols/config: configfs knobs under `${NETCONS_PATH}/userdata/*_enabled`; three test phases with random CPU affinity via `taskset`.
- Integration role: toggles metadata emission, sends `/dev/kmsg` writes pinned to a CPU, then inspects the received file for expected key/value lines.
- Dependencies: `lib_netcons.sh`, `taskset`, `uname`, `socat`.
- Risks: matches literal `echo` as task name because the sender is `taskset -c ... echo`; string checks are format-sensitive; remove file/pkill sequencing must stay clean.
- Study notes: distinguishes runtime system-provided metadata from user-provided userdata.
