# Research: sources/babeltrace/tests/lib/plugins/sfs.c

Source group: `group-000040-0657090a7d1f`
Grouped report: `Docs/researches/groups/group-000040-0657090a7d1f_research.md`

## `sources/babeltrace/tests/lib/plugins/sfs.c`
- Purpose: C plugin exporting one source, one filter, and one sink component class, used to exercise low-level plugin metadata and component-class ABI paths.
- Key symbols/config: sink `sink_consume()` and `sink_get_supported_mip_versions()`; dummy message-iterator init/finalize/next methods for source/filter; filter `flt_query_method()` returns an array `[object, copied params]`; extensive `BT_PLUGIN_*` macros declare component descriptions, help text, version `1.2.3yes`, query method, and MIP support.
- Dependencies/integration/risks: depends on Babeltrace C API, `glib`, and `common/assert.h`. This file is ABI-relevant: macro usage defines exported plugin/component metadata and method tables, while the query method demonstrates ownership/copy rules for `bt_value` results.
