# Research: sources/bpf-next/drivers/mtd/nand/onenand/onenand_samsung.c

Source group: `group-002335-7cf115d4b8ac`
Grouped report: `Docs/researches/groups/group-002335-7cf115d4b8ac_research.md`

## `sources/bpf-next/drivers/mtd/nand/onenand/onenand_samsung.c`
- Samsung controller glue for S3C64XX/S5PC1XX: S3C64XX emulates pseudo-BufferRAM through controller command windows, while S5PC110 mainly reuses generic logic but adds DMA-assisted reads and Samsung-specific wait/lock behavior.
- Important symbols/config: `struct s3c_onenand`, SoC split via `enum soc_type`, controller register/DMA constants, `s3c_onenand_{readw,writew,wait,command}()`, `s5pc110_read_bufferram()`, `s3c_unlock_all()`, and `s3c_onenand_setup()`. It depends on `samsung.h`, platform resources, and `onenand_scan()`.
- Risks/study notes: global static `onenand` makes the driver effectively single-instance; several “illegal access” cases only log and continue; S5PC110 IRQ DMA path waits for completion but always returns success, so timeout/error propagation is weak; PM hooks bypass the generic `onenand_suspend()/resume()` path.
