# Research: sources/bpf-next/drivers/mtd/devices/phram.c

Source group: `group-002331-01860d2023c7`
Grouped report: `Docs/researches/groups/group-002331-01860d2023c7_research.md`

## `sources/bpf-next/drivers/mtd/devices/phram.c`
- Purpose: Maps arbitrary physical memory into an `MTD_RAM` device, either from DT/platform resources or a `phram=` command-line/module parameter.
- Important symbols: `register_device()` allocates `struct phram_mtd_list`, maps physical memory with `memremap()` or `ioremap()`, and registers MTD; `phram_setup()` parses `name,start,len[,erasesize]`; `parse_num64()` supports `ki/Mi/Gi` suffixes; DT probe uses `IORESOURCE_MEM` and `no-map` to choose cached vs uncached mapping.
- Dependencies: platform bus, OF address parsing, Linux lockdown (`security_locked_down(LOCKDOWN_DEV_MEM)`), MTD core, module parameter plumbing.
- Integration role: Generic physical-memory-to-MTD adapter, useful for reserved RAM/ROM windows that should be exposed through MTD rather than normal memory management.
- Risks/study notes: direct mapping of physical memory is security-sensitive, hence lockdown gating; read/write/erase are raw memory ops with no local range validation; built-in and module parameter handling differ because early boot cannot safely allocate/resolve devices immediately.
