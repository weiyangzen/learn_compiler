# Research: sources/bpf-next/drivers/of/fdt_address.c

Source group: `group-002940-2955b3dbef62`
Grouped report: `Docs/researches/groups/group-002940-2955b3dbef62_research.md`

## `sources/bpf-next/drivers/of/fdt_address.c`
- Purpose: translates `reg` addresses from flat DT nodes up parent buses to CPU physical addresses without needing the fully unflattened tree.
- Important symbols/config: `struct of_bus`, default callbacks `fdt_bus_default_*`, `fdt_translate_one()`, `fdt_translate_address()`, exported `of_flat_dt_translate_address()`.
- Dependencies/integration: uses `libfdt`, `of_read_number()`, `initial_boot_params`, and count-validation macros from `of_private.h`; current file only registers the generic/default bus translator.
- Risks/study notes: translation stops if counts are invalid or `ranges` mapping misses; `#size-cells == 0` is treated as non-translatable; only the first `reg` address tuple is handled here, so callers must know that semantic.
