# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/io.c

Source group: `group-002916-c491d8aaa3aa`
Grouped report: `Docs/researches/groups/group-002916-c491d8aaa3aa_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/io.c`
- Purpose: implements bus-independent interrupt control, address translation, partition programming, and low-level interface init/reset helpers.
- Important functions: `wl1271_set_block_size()` negotiates bus block size if supported; interrupt wrappers call kernel IRQ primitives; `wlcore_translate_addr()` maps virtual driver address regions (`mem`, `reg`, `mem2`, `mem3`) into physical device offsets inside the currently programmed partition set.
- Partition programming: `wlcore_set_partition()` writes partition start/size registers and stores the active mapping in `wl->curr_part`. The comment explains the virtual-to-physical window model and notes WL18xx register reuse around PART3/logger support.
- Integration role: every higher-level `wlcore_read`/`wlcore_write` in `io.h`, plus debugfs raw memory access and command/event mailbox I/O, depends on this translation and partition state being correct.
- Dependencies: uses `wl->if_ops` for bus-specific operations and raw register writes; debug output is under `DEBUG_IO`.
- Risks: bad partition state breaks all translated accesses; the PART3 comment shows chip-family-specific register aliasing that is easy to misunderstand; translation out of range warns and returns `0`, which can turn logic bugs into accesses at address zero.
- Study notes: pair the large comment with `io.h` helpers; this is the core abstraction that lets generic code ignore chip memory remapping.
