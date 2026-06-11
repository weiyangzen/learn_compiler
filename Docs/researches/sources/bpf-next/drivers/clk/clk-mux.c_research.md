# Research: sources/bpf-next/drivers/clk/clk-mux.c

Source group: `group-001096-2daea2f50a20`
Grouped report: `Docs/researches/groups/group-001096-2daea2f50a20_research.md`

## `sources/bpf-next/drivers/clk/clk-mux.c`
- Purpose: generic adjustable mux clock implementation for MMIO selector fields, including table-based mappings and hiword-mask writes.
- Key symbols: `clk_mux_val_to_index()` / `clk_mux_index_to_val()` convert between register values and parent indices; `clk_mux_set_parent()` handles normal vs hiword update format; `__clk_hw_register_mux()` is the common allocator/registrar.
- Integration: exports standard ops (`clk_mux_ops`, read-only variant) and registration helpers used by many SoC-specific clock drivers.
- Risks/study notes: invalid register contents can make `clk_mux_get_parent()` return a negative error cast to `u8`; hiword validation only checks the selector field fits in the low 16-bit write window.
