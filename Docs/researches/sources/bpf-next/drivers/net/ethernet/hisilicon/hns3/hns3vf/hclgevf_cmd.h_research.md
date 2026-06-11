# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3vf/hclgevf_cmd.h

Source group: `group-002467-95c7af53a447`
Grouped report: `Docs/researches/groups/group-002467-95c7af53a447_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3vf/hclgevf_cmd.h`
Purpose: VF-side command/header definitions for command queues, TQP/vector mappings, queried resources, queue control, link state, and device-spec payloads.

Important symbols/configuration: command queue validity bits, TQP register geometry (`HCLGEVF_TQP_REG_OFFSET`, `HCLGEVF_TQP_REG_SIZE`), vector-chain struct `hclgevf_ctrl_vector_chain`, query structs (`hclgevf_query_res_cmd`, `hclgevf_dev_specs_*_cmd`), queue config structs, and wrapper macro `hclgevf_cmd_setup_basic_desc`.

Dependencies: Linux I/O/types, shared `hnae3.h`, and common command definitions from `hclge_comm_cmd.h`.

Integration role: this header is the VF-side firmware/command ABI surface. It defines the descriptor payloads used by VF control code elsewhere and mirrors PF concepts like queue/vector mapping and hardware resource discovery.

Risks: these are raw wire-format structures; bit assignments in `tqp_type_and_id`, `msixcap_localid_*`, and queue state flags must exactly match firmware. The header exposes no policy or validation on its own.

Study notes: compare with PF-side command and mailbox structures conceptually: VF commands handle device-local resource setup, while PF mailbox in this subset handles privileged operations the VF cannot do directly.
