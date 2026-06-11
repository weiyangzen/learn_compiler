# Research: sources/bpf-next/drivers/block/n64cart.c

Source group: `group-001066-bb99fcfbb4a4`
Grouped report: `Docs/researches/groups/group-001066-bb99fcfbb4a4_research.md`

## `sources/bpf-next/drivers/block/n64cart.c`
- Purpose: minimal read-only platform block driver for exposing an N64 cartridge address range as a disk using the PI DMA engine.
- Important symbols/configuration: module params `start` and `size` define the exposed window; `reg_base` points at the PI register block; `n64cart_do_bvec()` maps a bio segment for DMA and programs `PI_DRAM_REG`, `PI_CART_REG`, and `PI_WRITE_REG`; `n64cart_submit_bio()` iterates the bio synchronously.
- Dependencies: platform driver resource mapping, direct DMA mapping of bio vectors, block layer `submit_bio` interface, PI register semantics encoded locally.
- Integration role: simple embedded driver with no queueing model beyond per-bio synchronous processing. Probe creates one `gendisk`, marks it read-only, no partitions, and no explicit teardown path is implemented.
- Risks: `reg_base` is global, so the code is effectively single-instance; DMA completion is polled with busy-wait loops; alignment is only `WARN_ON_ONCE`, not enforced as hard failure before DMA; there is no write path or hotplug/unload logic.
- Study notes: this is useful as a compact example of a block driver using `submit_bio` directly instead of blk-mq. The core execution path is probe-time disk creation plus `bio_for_each_segment()` DMA pulls from cart space into RAM.
