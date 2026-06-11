# Research: sources/bpf-next/drivers/mtd/mtd_virt_concat.c

Source group: `group-002333-da3e6454fa68`
Grouped report: `Docs/researches/groups/group-002333-da3e6454fa68_research.md`

## `sources/bpf-next/drivers/mtd/mtd_virt_concat.c`
- Purpose: device-tree-driven virtual concatenation layer that joins multiple partition MTDs into a synthetic concat MTD based on the `part-concat-next` property.
- Key symbols/config: `mtd_virt_concat_node` stores the referenced DT nodes and the backing `struct mtd_concat`; `mtd_virt_concat_node_create()` scans DT for concat chains; `mtd_virt_concat_add()` associates arriving partitions with pending concat items; `mtd_virt_concat_create_join()` creates/registers the virtual device with a generated `name1-name2-...-concat` name.
- Dependencies/integration/risk: tightly integrated with `mtdcore`, `mtdpart`, OF APIs, and `mtd_concat_create()`. Risks are lifecycle complexity and partial-failure recovery: destroy paths re-add child MTDs and manually touch partition lists, so this code is worth reading together with `mtdcore.c` and `mtdpart.c`.
