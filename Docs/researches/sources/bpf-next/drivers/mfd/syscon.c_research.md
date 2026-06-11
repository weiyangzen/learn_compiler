# Research: sources/bpf-next/drivers/mfd/syscon.c

Source group: `group-002295-3c82317d6a9a`
Grouped report: `Docs/researches/groups/group-002295-3c82317d6a9a_research.md`

## `sources/bpf-next/drivers/mfd/syscon.c`
**Purpose:** central syscon registry that lazily creates or registers `regmap`s for DT nodes and exposes lookup helpers by node, phandle, or compatible string. **Key symbols:** global `syscon_list`, `of_syscon_register()`, `device_node_to_regmap()`, `syscon_node_to_regmap()`, `of_syscon_register_regmap()`. **Dependencies/integration:** uses DT resources, optional MMIO clocks, optional resets, optional hardware spinlocks, and cached per-node registration; many other kernel drivers depend on these exported lookup APIs. **Risks/study notes:** creation path has nuanced policy: generic `device_node_to_regmap()` can instantiate any node without checking resources, while `syscon_node_to_regmap()` only auto-creates for `"syscon"` compatibles and manages clocks/resets; lifetime is global and persistent once inserted.
