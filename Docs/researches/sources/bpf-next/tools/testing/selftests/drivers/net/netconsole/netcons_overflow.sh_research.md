# Research: sources/bpf-next/tools/testing/selftests/drivers/net/netconsole/netcons_overflow.sh

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/netconsole/netcons_overflow.sh`
- Purpose: checks maximum userdata item capacity and failure on overflow.
- Important symbols/config: `MAX_USERDATA_ITEMS=256`, matching a constant in `drivers/net/netconsole.c`; creates entries under `${NETCONS_PATH}/userdata/`.
- Integration role: populates the configfs userdata tree through helper `set_user_data`, then directly tries one extra `mkdir` to ensure rejection.
- Dependencies: `lib_netcons.sh`, configfs-backed netconsole userdata support.
- Risks: hard-coded limit must track kernel source; failure is inferred from mkdir rejection, not from higher-level API behavior.
- Study notes: exercises configfs object-count enforcement rather than packet transmission.
