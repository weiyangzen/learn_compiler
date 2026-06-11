# Research: sources/bpf-next/include/linux/qed/tcp_common.h

Source group: `group-003805-3c762ffb6997`
Grouped report: `Docs/researches/groups/group-003805-3c762ffb6997_research.md`

## `sources/bpf-next/include/linux/qed/tcp_common.h`
TCP offload engine ABI definitions: connect mode/IP version enums, initial parameters, two offload parameter layouts, update payloads, and upload/state export payloads. It is dense with manual flag masks and serialized TCP state fields, so study should focus on `tcp_offload_params`, `tcp_offload_params_opt2`, and `tcp_update_params`; main risks are version drift between variants, endian/layout sensitivity, and incorrect flag handling in caller code.
