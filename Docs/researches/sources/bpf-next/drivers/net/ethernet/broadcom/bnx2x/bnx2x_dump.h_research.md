# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_dump.h

Source group: `group-002405-9f1facd53b2a`
Grouped report: `Docs/researches/groups/group-002405-9f1facd53b2a_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_dump.h`
- Purpose: data-only register-dump metadata for the driver’s ethtool dump facility: chip IDs, dump header ABI, preset sizes, paged-register descriptors, and large address tables describing what to read.
- Important symbols/configuration: `struct dump_header` is the on-wire/userspace dump prefix; `struct reg_addr` and `struct wreg_addr` describe normal and special register ranges; `reg_addrs[]`, `idle_reg_addrs[]`, `page_*` arrays, and `dump_num_registers[][]` define the dump contents and expected lengths per chip/preset.
- Dependencies: depends only on kernel integer types and `ARRAY_SIZE`; consumed by `bnx2x_ethtool.c`, which interprets these tables with `REG_RD/REG_WR`.
- Integration role: effectively an ABI/schema file for register dumps. The ethtool code trusts these tables to size buffers, select chip-compatible regions, and emit dumps matching userspace expectations for each preset.
- Risks: the tables are hand-maintained and opaque; any mismatch between `dump_num_registers`, preset masks, and actual ranges will corrupt dump sizing or buffer traversal; because the header defines huge `static const` objects, including it in multiple C files would duplicate large read-only data.
- Study notes: the useful mental model is “preset-filtered register catalog.” The interesting special cases are paged reads (`page_write_regs_*` + `page_read_regs_*`) and CAM-like `wreg_addr_*` entries, which require procedural handling rather than a simple linear dump.
