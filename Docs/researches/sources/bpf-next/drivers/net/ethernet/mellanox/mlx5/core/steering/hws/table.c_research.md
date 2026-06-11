# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/table.c

Source group: `group-002573-6cb0461dc2ae`
Grouped report: `Docs/researches/groups/group-002573-6cb0461dc2ae_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/table.c`
- Purpose: creates/destroys HWS tables, their default firmware flow tables, and the “default miss” chaining between tables.
- Important symbols: `mlx5hws_table_create_default_ft()` allocates the anchor FT and, for FDB, connects it to a shared default-miss table; `mlx5hws_table_connect_to_miss_table()` rewires miss handling either to another table’s FT or matcher RTCs; `mlx5hws_table_set_default_miss()` maintains the reverse-link list.
- Dependencies: command layer functions for FT create/modify/destroy, default STC acquisition, matcher lists, and `ctx->ctrl_lock`.
- Integration role: this is the structural control-plane object above matchers; matchers hang off `tbl->matchers_list`, and miss routing is updated as matchers/tables come and go.
- Risks: support is effectively limited by `mlx5hws_table_get_fw_ft_type()` to FDB tables in this subset; miss-table rewiring depends on capability `ignore_flow_level_rtc_valid`; list membership for `default_miss.next/head` must stay consistent or destroy paths reject the table.
- Study notes: the connection model is “last FT of source table” -> either destination FT or destination first matcher RTC; when matchers exist, miss action and RTC are programmed separately.
