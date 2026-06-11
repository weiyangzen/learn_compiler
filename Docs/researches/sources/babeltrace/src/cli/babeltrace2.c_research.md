# Research: sources/babeltrace/src/cli/babeltrace2.c

Source group: `group-000010-d8f94f8403ee`
Grouped report: `Docs/researches/groups/group-000010-d8f94f8403ee_research.md`

## `sources/babeltrace/src/cli/babeltrace2.c`
Purpose: main executable implementation: signal handling, command dispatch, config printing, plugin/class lookup, query-based helper commands, graph creation, port auto-connection, stream-intersection support, graph run loop, and final error presentation.

Important symbols/configuration: `main()` wires `bt_config_cli_args_create_with_default()` to command execution; `find_*_component_class()` resolves component classes from loaded plugins; `print_value*()` pretty-prints `bt_value` trees with stable map-key ordering; `cmd_query()`, `cmd_help()`, `cmd_list_plugins()`, `cmd_print_ctf_metadata()`, and `cmd_print_lttng_live_sessions()` implement non-run commands; `cmd_run_ctx` holds graph, component maps, and optional stream-intersection data; `cmd_run_ctx_connect_*()` realizes parsed connection specs and can inject per-port `utils.trimmer` filters for stream intersection; `get_greatest_operative_mip_version()` computes graph MIP compatibility before graph creation; `cmd_run()` builds components, connects ports, and loops on `bt_graph_run()` handling `AGAIN` and interruption.

Dependencies/integration/risk/study notes: this is the execution hub above config parsing and below libbabeltrace; depends on global plugin registry, query helper, signal-driven interrupter, and many core Babeltrace graph/query APIs; biggest risks are complexity in dynamic port connection and trimmer insertion, reliance on query result schemas like `babeltrace.trace-infos`, global mutable state (`the_interrupter`, plugin registry, CLI log level), and many ownership-sensitive borrowed/refcounted object transitions.
