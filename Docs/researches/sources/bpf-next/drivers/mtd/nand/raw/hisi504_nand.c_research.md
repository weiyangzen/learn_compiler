# Research: sources/bpf-next/drivers/mtd/nand/raw/hisi504_nand.c

Source group: `group-002339-715de8a425ee`
Grouped report: `Docs/researches/groups/group-002339-715de8a425ee_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/hisi504_nand.c`
- Purpose: platform driver for the Hisilicon 504 NAND controller, wiring MMIO/DMA/IRQ handling into the raw NAND core’s legacy hooks plus `attach_chip`.
- Important symbols: `struct hinfc_host` carries controller/chip state, DMA addresses, cached address cycles, and IRQ status; register macros describe controller, DMA, IRQ, and ECC registers. Command flow is split across `hisi_nfc_cmdfunc()`, `set_addr()`, and per-command helpers like `hisi_nfc_send_cmd_readstart()` / `...pageprog()` / `...erase()`.
- ECC/configuration: host-side ECC support is only partially implemented. `hisi_nfc_ecc_probe()` accepts `ecc.size == 1024` and strength `16/24/40/8`, but only strength 16 is actually configured further; OOB layout support is only defined for 2 KiB pages and only exposes free bytes (`.ecc` returns `-ENOTSUPP`).
- Dependencies/integration: depends on DT-compatible `hisilicon,504-nfc`, two MMIO resources, one IRQ, coherent DMA buffers, and the Linux raw NAND legacy interface (`cmdfunc`, `read_byte`, `read_buf`, `write_buf`). It registers an MTD device after `nand_scan()`.
- Risks: suspend logic looks suspicious because it returns success when controller status bit is 0 and DMA start bit is set, which reads like “busy” rather than “idle”; `hisi_nfc_attach_chip()` ignores the return value of `hisi_nfc_ecc_probe()`; ECC correction accounting is implemented only for strength 16; page-size support is effectively limited to 2 KiB.
- Study notes: this driver mixes legacy byte/buffer access with controller-side full-page DMA transfers and caches the last read address to avoid redundant `READSTART` operations.
