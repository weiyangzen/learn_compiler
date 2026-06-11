# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_debugfs.c

Source group: `group-002468-6934cd746404`
Grouped report: `Docs/researches/groups/group-002468-6934cd746404_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_debugfs.c`
- Implements debugfs exposure for SQs, RQs, and a PF-only function configuration table, with one read-only file per field.
- Important symbols are `hinic_dbg_get_sq_info()`, `hinic_dbg_get_rq_info()`, `hinic_dbg_get_func_table()`, `create_dbg_files()`, and the `hinic_*_debug_add/rem()` plus init/uninit helpers; function-table reads use `hinic_port_msg_cmd(HINIC_PORT_CMD_RD_LINE_TBL, ...)`.
- Dependencies include debugfs, `hinic_dev`/queue structs, and firmware/port command infrastructure; integration role is postmortem/live inspection, not datapath control.
- Risks are maintenance and lifetime related: debugfs files store pointers into queue/device objects, so callers rely on add/remove ordering; field arrays are fixed strings and `field_id[64]` assumes no future overflow.
- Study note: the function-table path is particularly hardware-specific because it decodes a firmware line-table structure rather than ordinary software counters.
