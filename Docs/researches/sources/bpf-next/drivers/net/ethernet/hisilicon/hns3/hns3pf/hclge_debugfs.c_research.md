# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_debugfs.c

Source group: `group-002466-8243ecbb5601`
Grouped report: `Docs/researches/groups/group-002466-8243ecbb5601_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_debugfs.c`
- Purpose: large debugfs/seqfile implementation exposing hardware state, TM/DCB/QoS configuration, register dumps, VLAN/loopback/PTP info, MAC tables, FD state, reset/service info, and various diagnostic command outputs.
- Important symbols: `hclge_dbg_cmd_send()` is the reusable multi-BD debug command helper; `hclge_dbg_reg_info[]` maps debug command enums to firmware opcodes and register metadata; `hclge_dbg_cmd_func[]` maps user-facing debug commands to seqfile dump functions.
- Dependencies: `hclge_debugfs.h`, `hclge_err.h`, `hclge_main.h`, `hclge_regs.h`, `hclge_tm.h`, `hnae3.h`, plus many command structs from `hclge_cmd.h`. It uses TM query helpers, PTP query helpers, VLAN command helpers, and device capability tests.
- Integration role: this is the observability surface for PF internals. It decodes firmware command replies into human-readable debugfs output rather than changing configuration.
- Data model: many static `hclge_dbg_dfx_message` tables define label-to-register-index mappings for BIOS/SSU/IGU/RPU/NCSI/RTC/PPP/RCB/TQP diagnostics; dump functions either print a single descriptor set or iterate over queues/TCs/VFs/rules.
- Risks: heavy dependence on exact descriptor sizing and per-command BD counts; several dumps allocate descriptor arrays from firmware-reported counts, so bogus counts or firmware mismatches would be dangerous. Output paths also read mutable state under varying lock coverage; e.g. MAC list and FD rule walks do lock, but many other dumps assume stable hardware/driver state.
- Study notes: the file naturally splits into four areas: generic DFX register dumping, TM/DCB/QoS introspection, object/state dumps (MAC/UMV/VLAN/PTP/loopback), and command-dispatch registration. `hclge_dbg_get_read_func()` is the final lookup entrypoint.
