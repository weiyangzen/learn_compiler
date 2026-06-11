# Research: sources/bpf-next/drivers/clk/uniphier/clk-uniphier.h

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/uniphier/clk-uniphier.h`
Defines the Uniphier clock description ABI used by SoC-specific tables and registration helpers. `enum uniphier_clk_type` plus `struct uniphier_clk_data` model five clock kinds (`CPUGEAR`, fixed factor/rate, gate, mux) with per-type payloads in a union; parent limits are hard-capped by `UNIPHIER_CLK_CPUGEAR_MAX_PARENTS` and `UNIPHIER_CLK_MUX_MAX_PARENTS`. The `UNIPHIER_CLK_*` macros are table constructors for static manifests, and the `extern` arrays expose board/SoC clock tables to implementation files. Risks/study notes: the interface is data-driven and compact, but the macro API relies on callers supplying consistent `num_parents`, mask/value tables, and `idx` semantics; this header alone does not show lifetime/termination rules for the exported arrays.
