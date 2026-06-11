# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/qos.h

Source group: `group-002555-ed0446b00080`
Grouped report: `Docs/researches/groups/group-002555-ed0446b00080_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/qos.h`
- Declares QoS constants and APIs: byte-rate validation, max leaf count, SQ lifecycle helpers, TX datapath qid mapping, HTB setup, and MQPRIO rate-limit support.
- Integration note: this is the common surface used by HTB code, general `en` code, and any caller needing firmware QoS node IDs.
