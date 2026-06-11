# Research: sources/bpf-next/drivers/mtd/nand/onenand/onenand_base.c

Source group: `group-002335-7cf115d4b8ac`
Grouped report: `Docs/researches/groups/group-002335-7cf115d4b8ac_research.md`

## `sources/bpf-next/drivers/mtd/nand/onenand/onenand_base.c`
- Generic OneNAND MTD core: probes geometry/features, installs `mtd_info` method table, manages device state/locking, BufferRAM caching, read/write/OOB/erase/lock paths, bad-block interactions, panic write, and optional OTP/Flex-OneNAND handling. `onenand_scan()` and `onenand_release()` are the main exported lifecycle entry points.
- Key symbols/config: module params `flex_bdry[]` and `otp`; OOB layout providers for 32/64/128-byte OOB; address/command helpers such as `onenand_block_address()`, `onenand_command()`, `onenand_wait()`; read/write flows `onenand_*_ops_nolock()`; Flex-specific geometry/boundary code; feature detection in `onenand_check_features()`; exported helpers `onenand_addr()` and `flexonenand_region()`. Platform glue overrides behavior through `struct onenand_chip` hooks (`read_word`, `write_word`, `wait`, `read_bufferram`, `mmcontrol`, `enable`, `disable`, `scan_bbt`, etc.).
- Risks/study notes: this file is highly stateful and branchy across DDP/2-plane/MLC/Flex/OTP modes, so geometry and BufferRAM bookkeeping are the main correctness hotspots; error paths often collapse to `-EIO` after logging; Flex boundary changes can change visible erase regions/device size at runtime, so study `flexonenand_*`, `onenand_update/check/invalidate_bufferram()`, and the `FL_*` state transitions first.
