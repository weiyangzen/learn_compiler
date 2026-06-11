# Research: sources/bpf-next/drivers/char/mem.c

Source group: `group-001087-40325d1869c8`
Grouped report: `Docs/researches/groups/group-001087-40325d1869c8_research.md`

## `sources/bpf-next/drivers/char/mem.c`
- Purpose: implements core character-memory devices under major `MEM_MAJOR`: `/dev/mem`, `/dev/null`, `/dev/zero`, `/dev/full`, optionally `/dev/port`, and wires in random/kmsg device entries.
- Important symbols: `read_mem`/`write_mem` do page-chunked physical memory access with `page_is_allowed()`, `xlate_dev_mem_ptr()`, and `copy_*_user`; `mmap_mem_prepare` validates PFN/size/range and sets remap actions; `read_zero`, `read_iter_zero`, `splice_write_null`, `memory_lseek`, `open_port`, `memory_open`, `devlist[]`.
- Configuration/dependencies: behavior changes under `CONFIG_STRICT_DEVMEM`, `CONFIG_MMU`, `CONFIG_DEVPORT`, `CONFIG_PRINTK`, `CONFIG_TRANSPARENT_HUGEPAGE`; relies on MM/VMA helpers, lockdown/security hooks, architecture hooks like `valid_phys_addr_range`, `phys_mem_access_prot_allowed`, `arch_has_dev_port`.
- Integration role: central dispatch layer for classic device nodes; `chr_dev_init()` registers class `mem`, creates device nodes by minor, and delegates actual I/O semantics through per-device `file_operations`.
- Risks/study notes: `/dev/mem` paths are security-sensitive and architecture-specific; many code paths intentionally weaken semantics for compatibility (`/dev/zero` private mmap made anonymous, `/dev/full` only errors on write); note the special `allowed == 2` case returning zeros for restricted physical pages.
