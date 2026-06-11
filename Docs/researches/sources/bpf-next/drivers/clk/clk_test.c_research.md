# Research: sources/bpf-next/drivers/clk/clk_test.c

Source group: `group-001100-1b7be5417ce6`
Grouped report: `Docs/researches/groups/group-001100-1b7be5417ce6_research.md`

## `sources/bpf-next/drivers/clk/clk_test.c`
- Purpose: broad KUnit coverage for clk core behavior: basic rates, uncached clocks, range enforcement, mux parent selection, orphan transitions, notifier delivery, `CLK_SET_RATE_PARENT` forwarding, `clk_parent_data` lookup, assigned-clock-rates DT defaults, and `clk_hw_get_dev/of_node`.
- Important symbols/configuration: lightweight fake providers are built from `clk_dummy_context`, `clk_multiple_parent_ctx`, and related structs, with custom `clk_ops` variants (`clk_dummy_rate_ops`, maximize/minimize ops, mux ops, no-reparent ops). Tests use many `CLK_HW_INIT*` macros, OF overlays, and KUnit parameterization (`KUNIT_ARRAY_PARAM`, `KUNIT_CASE_PARAM`).
- Dependencies: CCF public/provider APIs, internal `clk.h`, OF/platform-device KUnit helpers, overlay fixtures from `kunit_clk_assigned_rates.h`, and the parent-name constants header.
- Integration role: documents intended CCF semantics through executable examples, especially around consumer-visible API behavior and DT/provider resolution paths. It also exercises the KUnit helper layer from `clk_kunit_helpers.c`.
- Risks and study notes: several cases are explicitly `kunit_skip()` with FIXME comments, which is useful evidence of known core gaps in range propagation across parent/child relationships and reparenting. The single-parent mux tests also capture a non-obvious behavior of `__clk_mux_determine_rate_closest()` around lower-than-parent requests. The leaf-mux forwarding tests are especially important for understanding why forwarded `clk_rate_request.best_parent_hw` must refer to the true selectable parent, not the immediate pass-through node.
