# Research: sources/bpf-next/include/linux/nvmem-provider.h

Source group: `group-003793-afbbbfa5b306`
Grouped report: `Docs/researches/groups/group-003793-afbbbfa5b306_research.md`

## `sources/bpf-next/include/linux/nvmem-provider.h`
- Purpose: provider/layout-side API for registering NVMEM devices and parsed layouts.
- Important symbols/config: callback typedefs (`nvmem_reg_read_t`, `nvmem_reg_write_t`, `nvmem_cell_post_process_t`), `enum nvmem_type`, `struct nvmem_keepout`, `nvmem_cell_info`, `nvmem_config`, `nvmem_layout`, `nvmem_layout_driver`, plus register/unregister helpers and OF layout-container lookup.
- Dependencies/integration: depends on device model and GPIO consumer; providers describe raw storage geometry/access callbacks while optional layouts add runtime-discovered cells.
- Risks/study notes: `nvmem_config` has many policy knobs (`read_only`, `root_only`, `ignore_wp`, legacy OF cells, keepouts); provider bugs here can expose wrong offsets/sizes or write into protected regions. Layouts are effectively plugins and add another lifecycle layer.
