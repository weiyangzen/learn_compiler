# Research: sources/babeltrace/src/plugins/text/details/colors.h

Source group: `group-000036-c57da8fadefb`
Grouped report: `Docs/researches/groups/group-000036-c57da8fadefb_research.md`

## `sources/babeltrace/src/plugins/text/details/colors.h`
Purpose: tiny inline color adapter layer for the `details` sink.

Important symbols/configuration: one helper per foreground/background/style escape sequence; each returns `""` unless `ctx->details_comp->cfg.with_color` is true.

Dependencies: `bt_common_color_*()` helpers from `common/common.h` and the `details_write_ctx` definition from `write.h`.

Integration role: keeps rendering code branch-light by centralizing the color-on/off check.

Risks: none significant; every call relies on a live `details_write_ctx`.

Study notes: this header is intentionally repetitive; the pattern matters more than the individual functions.
