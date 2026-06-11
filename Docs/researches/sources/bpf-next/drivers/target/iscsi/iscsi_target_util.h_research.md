# Research: sources/bpf-next/drivers/target/iscsi/iscsi_target_util.h

Source group: `group-003355-13f4bb86cae7`
Grouped report: `Docs/researches/groups/group-003355-13f4bb86cae7_research.md`

## `sources/bpf-next/drivers/target/iscsi/iscsi_target_util.h`
- Purpose: declaration header for the broad iSCSI utility API.
- Important symbols/config: exports command/R2T lookup helpers, queue operations, timer entry points, login response/stat helpers, and raw `rx_data`/`tx_data`; also defines `MARKER_SIZE`.
- Dependencies/integration/risk/study: this header maps the util module’s cross-cutting surface area; the breadth of prototypes is a clue that `iscsi_target_util.c` is a high-fan-in dependency and likely a hotspot for lifecycle coupling.
